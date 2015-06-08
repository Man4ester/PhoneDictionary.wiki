Welcome to the **PhoneDictionary** wiki!
Here you can find the best way how to work with the project.

# Developer configurations
##Git configurations
###Steps to initial git
In the folder with project you should call the following code to initial local git configuration:
<br>``git config --local user.email "your_email"``
<br>where ``your_email`` will be your identifier for the project
## SQL configurations
### New scripts
* All new scripts must be created in the ``sql-files`` folder and file name must ends with ".sql" suffix.
* All lines started with "#" will be ignored to run in the SQL.

### Run migration
SQL database schema will be automatic created if you will call the following command in the *PhoneDictionary" folder
<br>``gradle -q updateDB``
## IDE's
### Eclipse IDE
<br>
Eclipse is the main IDE, that we are using in our every day work. We love it :) and here you can find a lot of hacks, that we are using ;)
<br>**Code style**
<br>We are working in the team, so we are using the same code style. The same code style very easy to configure, the following you can find steps how to do it.
<br>**Steps:**
<br>1. Go into the _Preferences_. You can do it in two way:
 * short key: _Ctrl + ','_ (in the Mac OS : _Command + ','_);
 * search in the main menu _Window -> Preferences_(in the Mac OS: _Eclipse ->Preferences_).

<br>2. Choose Java -> Code Style -> Formatter preference.
<br>3. Click _'Import'_ and search in the _PhoneDictionary/config-source/_ folder file **eclipse-java-google-style.xml**
<br>4. Click _Ok_ and you should restart eclipse if it is necessary.

For hibernate configuration inside /resources/hibernate.cfg.xml

## Spring Boot instruction
* gradle version must be 2.3 + (version).
* for starting need execute(from 'phone' folder): 
 * gradle build 
 * java -jar build/libs/phone-0.0.1.jar.
 * or: gradle bootRun
<br>
***
After that must be last line 'websocketContainerCustomizer'. There is no any message like 'all is ok.'
* for checking result: http://localhost:8080/(browser) or 'curl localhost:8080' (Linux command line). You should see message 'Greetings from Spring Boot!'
