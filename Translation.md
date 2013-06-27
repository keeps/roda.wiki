To translate RODA to a new language one needs get the source files (as explained in...) and add new message files for the new language.
The message files containing localizable texts are listed bellow, separated by project.
 
* RODA-WUI (roda-ui/roda-wui)
  * src/main/resources/config/i18n/server/*.properties
  * src/main/resources/config/i18n/client/*.properties
  * src/main/resources/pt/gov/dgarq/roda/wui/common/fileupload/client/FileUploadConstants.properties
  * src/main/resources/pt/gov/dgarq/roda/disseminators/common/loading/client/LoadingConstants.properties

RODA-IN
./roda-ui/roda-in/src/main/resources/messages_pt_PT.properties
./roda-ui/roda-in/src/main/resources/messages_en.properties

RODA-CORE-SERVICES
./roda-core/roda-core-services/src/main/resources/pt/gov/dgarq/roda/core/ingest/messages.properties

RODA-PLUGINS
./roda-core/roda-plugins/ingest/Messages/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/messages.properties
./roda-core/roda-plugins/ingest/CheckSIPCoherenceTaskPlugin/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/CheckSIPCoherenceTaskPlugin_messages.properties
./roda-core/roda-plugins/ingest/IngestNotificationPlugin/src/main/resources/pt/gov/dgarq/roda/plugins/ingest/IngestNotificationPlugin_messages.properties

RODA-COMMON-METADATA
./roda-common/roda-common-metadata/src/main/resources/pt/gov/dgarq/roda/core/metadata/messages.properties