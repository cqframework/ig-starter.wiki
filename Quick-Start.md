# Getting Started
The easiest way to start a new Implementation Guide (IG) that uses a Content IG Template is to begin with a copy of the [CQF ig-starter IG](https://github.com/cqframework/ig-starter).

This project includes the basic structure of an IG that uses the CQF base IG template.

# Quick-Start

To create your new IG, copy the content (with the exception of the .git directory) of [ig-starter](https://github.com/cqframework/ig-starter) to a new directory. Once copied, the first step is to ensure that the IG is building in its initial state.

This is done by first running the 'updatePublisher' script, ensuring the publisher is up to date.

Then run the 'genonce' script that's included in the IG.

Once both scripts have been run, open up output/index.html to ensure the IG has built with an initial state.

Please check the Dependencies section if build errors occur.

If this build fails and you're unable to determine why, please log an Issue in the GitHub repository of the [ig-starter](https://github.com/cqframework/ig-starter/issues). Once you're able to successfully build the IG you can begin changing filenames and values to better suit your new IG.

The /input/ig-starter.xml file contains your ImplementationGuide resource. By convention the name of this file should be the name of your IG. Once you've renamed that file, you'll want to update the value for "IG" in your ig.ini file to reflect the change. The template can also be updated by updating this files 'template' value.

Some possible values could be:

    - cqf.fhir.template 
    - cqf.fhir.content.template
    - who.fhir.template

You'll also want to change the appropriate values in the ImplementationGuide. Once you've done this and the IG is building, you can begin adding content and resources to your guide.

Adding content to a content-IG can involve updating the project's xml file by adding additional pages or parameters, adding additional pages to the input/includes directory, updating the input/includes menu.xml file, as well as adding additonal pages to the input/pagecontent directory.

After changes have been made, rerun the 'genonce' script to see the new results.

## Local Build

The HL7 IG Publisher is used to run the build process.

The jar is included with the IG-starter project [CQF ig-starter IG](https://github.com/cqframework/ig-starter) and can also be updated by using the 'updatePublisher' script.

## Dependencies

Before the instructions in the above "Quick-Start" section will work, you need to install several primary dependencies.

### Java

Go to [http://www.oracle.com/technetwork/java/javase/downloads/](
http://www.oracle.com/technetwork/java/javase/downloads/) and download the
latest (version 8 or higher) JDK for your platform, and install it.

### Ruby

Jekyll requires Ruby version 2.1 or greater.  Depending on your operating
system, you may already have Ruby bundled with it.  Otherwise, or if you
need a newer version, go to [https://www.ruby-lang.org/en/downloads/](
https://www.ruby-lang.org/en/downloads/) for directions.

### Jekyll

Go to [https://jekyllrb.com](https://jekyllrb.com) and follow the
instructions there, for example `gem install jekyll bundler`.  The end
result of this should be that the binary "jekyll" is now in your path.

## Notes

Additional documentation about the publisher can be found at:

https://wiki.hl7.org/IG_Publisher_Documentation

