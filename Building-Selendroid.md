**IMPORTANT: A normal selendroid user does not need to follow this steps, the selendroid gem is doing this for you.**


For building Selendroid from scratch (only needed for commiters!) you have to follow the following steps:

        git clone https://github.com/DominikDary/selendroid.git
        cd selendroid/selendroid-server
        mvn install -Dandroid.renameInstrumentationTargetPackage=org.openqa.selendroid.testapp

**Important**: You must replace *org.openqa.selendroid.testapp* with the default package of your app.