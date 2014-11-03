Now there is a new easier way to translate RODA to another language, with no need for technical skills, using Transifex. To check how to translate RODA using just source code please refer to the section "Translate using source code" below.

# Translate using Transifex

To start, go the site [https://www.transifex.com/projects/p/roda/](https://www.transifex.com/projects/p/roda/) and click the button **"Help translate RODA"**. 

If you don't have an account create one or select one of the easy sign-up options. After log-in, add yourself to the RODA Community team and start translating RODA into one of the languages already being worked on. 

If your language is not on the list, click the button "Request language" for us to evaluate adding this new language to RODA.


# Translate using source code

To translate RODA to a new language one needs get the source files (as explained in the [Developer guide](Developer-guide#wiki-get-source-code)) and add new message files for the new language.
The existing message files containing localizable texts are listed bellow, separated by project.
 
* RODA-WUI (roda-ui/roda-wui)
  * src/main/resources/config/i18n/server/*.properties
  * src/main/resources/config/i18n/client/*.properties
  * src/main/resources/pt/gov/dgarq/roda/wui/common/fileupload/client/FileUploadConstants.properties
  * src/main/resources/pt/gov/dgarq/roda/disseminators/common/loading/client/LoadingConstants.properties

* RODA-IN (roda-ui/roda-in)
  * src/main/resources/messages_*.properties

* RODA-CORE-SERVICES (roda-core/roda-core-services)
  * src/main/resources/pt/gov/dgarq/roda/core/ingest/messages.properties

* RODA-PLUGINS (roda-core/roda-plugins)
  * ingest/Messages/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/messages.properties
  * ingest/CheckSIPCoherenceTaskPlugin/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/CheckSIPCoherenceTaskPlugin_messages.properties
  * ingest/IngestNotificationPlugin/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/IngestNotificationPlugin_messages.properties

* RODA-COMMON-METADATA (roda-common/roda-common-metadata)
  * src/main/resources/pt/gov/dgarq/roda/core/metadata/messages.properties

## Add a new language

To add a new language (French, for example) to RODA-IN, one needs create a new text file  **src/main/resources/messages_fr.properties** or copy one of the existing ones in the same directory (like messages_en.properties) and replace the English sentences and words by the French versions, like in the following example.

Extract from English version of **src/main/resources/messages_en.properties** 
```properties
...
MainPanel.action.UPDATE=Update plan
MainPanel.action.CREATE_SIP=Create
MainPanel.error.CREATE_SIP=An error occurred while creating package: %1$s
...
```
Extract from French version **src/main/resources/messages_fr.properties** 
```properties
...
MainPanel.action.UPDATE=Actualiser le plan
MainPanel.action.CREATE_SIP=Créer
MainPanel.error.CREATE_SIP=Une erreur s'est produite lors de la création de package: %1$s
...
```

### RODA-WUI

To add a new language (French, for example) to RODA-WUI, besides creating new message files like explained before, one needs to do the following steps for the new language icon to appear in the interface:

1. Edit file [src/main/resources/pt/gov/dgarq/roda/wui/main/Main.gwt.xml](https://github.com/keeps/roda/blob/master/roda-ui/roda-wui/src/main/resources/pt/gov/dgarq/roda/wui/main/Main.gwt.xml) and change it accordingly to the instructions in [GWT guide](https://developers.google.com/web-toolkit/doc/latest/DevGuideI18nLocale#LocaleModule).

2. Download you flag icon from [famfamfam flags](http://www.famfamfam.com/lab/icons/flags/) and add in to folder [src/main/resources/config/i18n/client/flags](https://github.com/keeps/roda/tree/master/roda-ui/roda-wui/src/main/resources/config/i18n/client/flags).

3. Edit file [src/main/java/config/i18n/client/flags/FlagsBundle.java](https://github.com/keeps/roda/blob/master/roda-ui/roda-wui/src/main/java/config/i18n/client/flags/FlagsBundle.java) and add the new ImageResource for the new flag image.
```java
public ImageResource fr();
```

4. Edit file [src/main/java/config/i18n/client/LanguageSwitcherPanel.java](https://github.com/keeps/roda/blob/master/roda-ui/roda-wui/src/main/java/config/i18n/client/LanguageSwitcherPanel.java) and add a line to the default constructor like this
```java
languages.put("fr", flags.fr().createImage());
```

5. Compile roda-wui and you're ready to go.