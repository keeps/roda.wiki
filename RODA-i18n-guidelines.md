To translate RODA to a new language one needs get the source files (as explained in...) and add new message files for the new language.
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

Add a new language

To add a new language (French, for example) to RODA-IN, one needs create a new text file  **src/main/resources/messages_fr.properties** or copy one of the existing ones in the same directory (like messages_en.properties) and edit the file
``
MainFrame.TITLE=RODA-in %1$s
dasd`dasdas`
MainFrame.OUTDATED = <html><p><strong>RODA-in is outdated!</strong></p> <p>Download version %1$s at <br><a href="%2$s">%2$s</a></p>

MainPanel.status.DEFAULT=RODA SIP Creator
``