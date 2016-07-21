Suppose there are 4 modules in Android studio, all of them need “gson.jar” to parse the data. 

We can add dependency in every module. But when the project become bigger and bigger, more and more jars are added in the project. Should we add dependency to every module?

There is another good solution. Add the dependency to common and the other modules add common module to their dependency.

***Create Config.gradle***

1.Create “**config.gradle**”in root project

2.Add “apply from: "**config.gradle**” in build.gradle(in root project)

***Add Dependency***

3 Add common module dependency to build.gradle(demo) and build.gradle(app)
