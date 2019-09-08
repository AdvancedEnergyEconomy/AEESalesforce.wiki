Salesforce development, especially for custom Apex or SOQL code, requires a specific deployment and testing process.

Please Follow Salesforce's Apex best practices:
https://developer.salesforce.com/blogs/developer-relations/2015/01/apex-best-practices-15-apex-commandments.html
Here are two of the most important ones to keep in mind:
## 6 Thou shalt only use one trigger per object
How many Account triggers does your org currently have? 1?  5? 10? More?  Generally speaking, multiple triggers across the same object greatly increase the complexity of your Salesforce application.  Furthermore, one trigger is not guaranteed to fire before another trigger. By consolidating any triggers, your application is less prone to mistakes and defects, and business processes are much easier to maintain.

## 7 Thou shalt keep logic outside of triggers
Triggers should only contain a handful of lines of code, used for calling methods.  The trigger itself should only be used for managing execution order, and delegate all else to a separate Apex class such as a trigger handler.  For an example of a trigger handler pattern, check out Force.com MVP Kevin O’Hara’s SFDC Trigger Framework.  Also, when you’re managing the execution order in your trigger, keep in mind the order of execution for other Salesforce components.

## 8 Thou shalt have a happy balance between clicks and code
Salesforce provides a tremendous amount of declarative functionality with workflow, flow, validation rules, formulas, and more.  Knowing when to use those declarative features rather than jumping straight into an Apex or Visualforce solution separates the great developers from the rest of the pack.  This is especially important as the next few releases are bringing some amazing declarative functionality, including Process Builder.  Process Builder has the capability to declaratively build simple triggers – eliminating the need to code them!

# Dev Env
Our best practice is to use the [built in web based IDE called the Developer Console](javascript:openPopupFocus%28%27https%3A%2F%2Fna45.salesforce.com%2F_ui%2Fcommon%2Fapex%2Fdebug%2FApexCSIPage%27%2C%20%27DeveloperConsole%27%2C%201000%2C%20800%2C%20%27width%3D1000%2Cheight%3D800%2Cresizable%3Dyes%2Ctoolbar%3Dno%2Cstatus%3Dno%2Cscrollbars%3Dyes%2Cmenubar%3Dno%2Cdirectories%3Dyes%2Clocation%3Dno%2Cdependant%3Dno%27%2C%20false%2C%20false%29%3B)
See article - https://help.salesforce.com/articleView?id=code_dev_console_opening.htm&type=5

It is possible to use an Eclipse setup but it largely not worth the effort unless you are doing lots of Salesforce Dev work.

**Version control must be done manually by checking in changings to this repo.**

# Staging / Dev Env aka Salesforce Sandbox
When opening the `Developer Console` in the sandbox, you are able to make direct changes to Apex triggers and classes. They can be found by using the IDE to open the files. This allows you to write and debug code, interacting with staging data or script generated test data from Salesforce tests.

# Testing
Apex triggers all require code coverage. There must be a correspond file, following the Salesforce naming convention for Apex triggers. I.e. `MyTrigger.trg` must have a corresponding file `TestMyTrigger.cls`
Tests are written as `Apex Classes` while Apex Triggers have their own file type.

# Deployment
[Overview Video](https://www.dropbox.com/s/qlbl4rx0p8booqm/Salesforce%20Deployment%20Process.mp4?dl=0)

In order to deploy any Apex code changes to Prod you must:
1. All tests are passing
2. Apex code has at least 75% coverage
More info here: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_code_coverage_intro.htm

If the above requirements are met, you can start the deployment process:
1. Create an outbound change set in the sandbox env
2. Indicate any fields, new code, apex classes, etc that are part of the change set
3. Upload change set to Production **Note: You may need to change permissions on a sandbox via Production to allow that Sandbox env to upload code to Production.**
4. Open Production
5. Accept the inbound change set. This will attempt to deploy code but ONLY AFTER all tests have successfully run and greater than 75% unit test coverage is detected.

