Welcome to the AndroidGradleConfiguration wiki!
Gradle is used in Android studio. Most of the time we use gradle just for adding new libraries. However, gradle can do much more things than that. Suppose every time we want to create two new apks, one is signed apk for product, another is unsigned apk for test. If we don’t use gradle, we have manually do that. But you know thanks for gradle’s build time, we should waste a long time on waiting. If there is an way can do that? Here we will talk about how to use gradle in Android studio.

Build Variants(Flavors)
If you want to manage your dependencies and signing configurations, please configure build variants to create different versions of your app from a single project.

1.Create a Project and Demo Module (Change Demo Module’s Activity to DemoMainActivity)
        1)	Add Flavors

productFlavors {
###     full {
`###         applicationId "common.tpd.android.samsungpay.com.gradlesetting"`
`###         minSdkVersion 21`
`###         versionCode = 1`
`###         manifestPlaceholders = [launchActivityName: "common.tpd.android.samsungpay.com.demo.MainActivity", launchAppName: "GradleDemo"]`
`###     }`


`###     demoFW {`
`###         applicationId "common.tpd.android.samsungpay.com.demo"`
`###         minSdkVersion 19`
`###         versionCode = 4`
`###         manifestPlaceholders = [launchActivityName: "common.tpd.android.samsungpay.com.demo", launchAppName: "Demo"]`
`###     }`
`### }`



2.Add manifestPlaceholders in defaultConfig

`    manifestPlaceholders =  [launchActivityName: "common.tpd.android.samsungpay.com.demo.MainActivity", launchAppName: "GradleDemo"]`


3.Open Build Variants , select Different Build Variant and Run project to see the difference


