## How to test in dev environment
### Prepare extension repo
1. clone https://github.com/Microsoft/vscode-azureappservice
2. cd vscode-azureappservice
3. npm install

### Prepare dependency repo
1. clone https://github.com/Microsoft/vscode-azuretools
2. cd vscode-azuretools/appservice
3. npm install
4. npm run build
5. npm link

### Link dependency
1. under the extension folder (vscode-azureappservice)
2. npm link vscode-azureappservice

### Run
1. Hit `F5`

## Linux Web App Runtime for Testing
- Java 8
- Tomcat 8.5 - Java 8
- Tomcat 9.0 - Java 8
- WildFly 14 - Java 8 [Preview]
- Java 11
- Tomcat 8.5 - Java 11
- Tomcat 9.0 - Java 11

## Windows Web App Runtime for Testing
- Java 8
  - 1.8 (Auto-Update)
  - 1.8.0_181 (Azul) (Newest)
- Java 11
  - 11 (Auto-Update)
  - 11.0.2 (Azul) (Newest)
- Java Container
  - Tomcat
    - 8.5 (Auto-Update)
    - 9.0 (Auto-Update)
  - Jetty
    - 9.1 (Auto-Update)
    - 9.3 (Auto-Update)

## Create App Service
- Can create new Web App with the different runtime stacks above
- Smart Default
  - If the workspace root path contains `pom.xml` or `build.gradle`, the user will only be asked website name and runtime stack. (**PricingTier defaults to P1v2, OS defaults to Linux**)
  - Otherwise, the user will be asked for all the options.

## Deploy
- The user can deploy a war file to a Linux Java Tomcat & WildFly Web App by:
  - Right-click a .war file to deploy it
  - Right-click the Java Web App in App Service Explorer
    - Will prompt all the war files in the workspace, or the user can browse to select one
- The user can deploy a jar file to a Linux Java SE Web App by:
  - Right-click a .jar file to deploy it
  - Right-click the Java Web App in App Service Explorer
    - Will prompt all the jar files in the workspace, or the user can browse to select one
  - The user will be prompted to enter a port to configure the application settings if there is not "PORT" configuration in app settings
  - The user will not be disturbed if there is already a "PORT" configuration in app settings
- The user could press ESC from the port input dialog to cancel the deploy
- The user could not get "Deploy to Web App..." command when right-clicking a file whose extension is not jar or war

## Deploy to Slot
- Can create a new slot from the explorer
- Can Deploy to that slot
- Can access the website after deployment finished