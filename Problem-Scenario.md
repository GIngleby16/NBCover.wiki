Pull the code from the NBCover repository.  Run the plugin - when the new IDE window opens (with the plugin loaded) open the NBCover project to use as an example.

Right click on a NB Module and you should see a Cover Configuration... menu option near the bottom of the context-menu.  That opens my Cover Configuration Panel.

The JaCoCo Code Coverage plugin can generate reports/counts but it requires some configuration information e.g.
* Packages to include in report
* Location of source code

In EclEmma for Eclipse users can easily see what modules and dependencies are available for inclusion.  They can easily customize their reports by selecting the packages they want included.

![EclEmma Screenshot](https://drive.google.com/uc?id=0B5xEn4nDS9p4MlJsMUdtRGNTX1U)

I am attempting to provide similar functionality in NBCover.

I can find the source directories easily using the following code:

        Sources source = ProjectUtils.getSources(project);
        SourceGroup[] groups = source.getSourceGroups(JavaProjectConstants.SOURCES_TYPE_JAVA);
        for (SourceGroup group : groups) {            
            DefaultMutableTreeNode pathNode = new DefaultMutableTreeNode(projectName + " - " + FileUtil.getRelativePath(projectdir, group.getRootFolder()));
            node.insert(pathNode, node.getChildCount());
        }

I have not been able to find a similar solution for obtaining a list of Library dependencies.

The following code finds jars in my module but they are not necessarily dependencies/Wrapped jars.

        groups = source.getSourceGroups("generic");
        for(SourceGroup group: groups) {
            Enumeration<? extends FileObject> files = group.getRootFolder().getData(true);
            while(files.hasMoreElements()) {
                FileObject file = files.nextElement();
                
                // temp exclude obvious NB platform jars
                if(file.getName().startsWith("org-"))
                    continue;
                
                // temp exclude jars already included
                String filePath = file.getPath();
                if(analyzedLibraries.contains(filePath))
                    continue;
                analyzedLibraries.add(filePath);
                
                if(file.getExt().equals("jar")) {
                    DefaultMutableTreeNode pathNode = new DefaultMutableTreeNode(filePath);
                    node.insert(pathNode, node.getChildCount());
                }
            }
        }

**What I would like:**

* A way to get a list of Libraries my module requires (This information can be seen in the IDE/Projects-View/Libraries Node)
* A way to get the source location for a Wrapped Jar that has source specified (The Sources/SourceGroup code does not find sources attached to wrapped jars)
* A way to get the packages contain within a jar


As you can see here I'm finding too many/unwanted jars:

![](https://drive.google.com/uc?id=0B5xEn4nDS9p4bjJvaFVvaDJQTE0)


## A real world example:

I create a NetBeans Module Suite with two modules.
###CoverageSuite
+ Module CoveragePlugin
+ Module Glazed Lists

The Glazed Lists Module simply exposes a Wrapped Jar:

###Glazed Lists
+ Source Packages
  + com.delta.glazed (no files in this package)
+ Libraries
  + JDK 1.7 (Default)
  + **glazed_lists_java15.jar**  (Wrapped Library)

### Coverage Plugin
+  Source Packages
 + com.delta.coverage
 + com.delta.coverage.actions
 + com.delta.coverage.ui
+ Unit Test Packages
 + com.delta.test
+ Libraries
 + JDK 1.7 (Default)
 + **commons-io-2.4.jar** (Wrapped Library)
 + **jacocoagent.jar** (Wrapped Library)
 + **Actions APIs**
 + **Execution API**
 + **Dialog API**
 + **GlazedLists** (module reference)
 + **Project API**

The Jar files in bold are the ones I am trying to find and locate.  Also in the case of a Wrapped Library I'd like to locate the source code for this jar (if it was specified in the Module Dependencies dialog).

Ideally I'd like the solution to work for all project types and not just NBModules.  J2SE, J2EE and Web projects are also of interest if a generic solution can be found.  If not - NBModules are my preference.