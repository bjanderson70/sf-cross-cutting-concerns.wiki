# Common
![Common](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/common.png)

Common class utilities/helpers as well as yet to be determine future items. The table below outlines their purpose and may provide sample usage.

| Name | Description | Usage |
| - | - | - |
| **accc_NameValuePair** | Map of name/value pair, ie. Map<String, Object> |
| **accc_StopWatch** | simple stop watch |
| **accc_MessageTransformation** | transforms one type to another |accc_Log__e loge = new accc_Log__e(Message__c = 'hi'); <br> AcccApplicationLog__c apl = accc_MessageTransformation.translate(loge);|
| **accc_ApexPreviousTransactionResult**| handler for previous transaction | Database.SaveResult[] srList =Database.insert(accts, false);<br>accc_IPreviousTransactionResult trans = new accc_ApexPreviousTransactionResult(srList);<br>Boolean result = trans.processErrors(true);|
| **accc_ApexTestJSONDataFallback**| test values for JSON fallback resources|accc_IFallbackResources  fallback = new accc_ApexTestJSONDataFallback ();<br>Map<String, Object> nvPair = fallback.toMap();|
| **accc_ApexPlatformEventDispatcher** | wrapper for invoking platform event handler |accc_IApexPlatformEventHandler iplatEvt = new accc_LogPlatformEventHandler();<br>accc_ApexPlatformEventDispatcher.run(iplatEvt);|
| **accc_ApexUtilities**| commonly used Apex utilities |accc_ApexUtilities.isSandbox();|
| **accc_ApexMailMessageSender**| wrapper to send email | accc_ApexMessagePayload payload = setupMailPayload();<br>accc_IApexMessageSender sender = new accc_ApexMailMessageSender();<br><br>payload.attributes.put('Reply', 'replyto@test.com');<br>accc_ApexMessageSendResponse response = sender.send(payload);|
| **accc_IPreviousTransactionResult**| interface for accc_ApexPreviousTransactionResult |
| **accc_IFallbackResources**| interface for fallback resources |
| **accc_IConfigurationProvider**| interface for configuration resources|
| **accc_ApexApplicationException**| the framework exception |
| **accc_ApexMessagePayload**| wrapper/holder of a message payload |<br> accc_ApexMessagePayload payload = new accc_ApexMessagePayload();<br> payload.attributes.put('Recipients', new List<String> {'test@nowhere.com'});<br>payload.attributes.put('CC', new List<String> {'testcc@nowhere.com'});<br>payload.attributes.put('BCC', new List<String> {'testbcc@nowhere.com'});<br>payload.attributes.put('Subject', 'Testing');<br>payload.attributes.put('DisplayName', 'Ms Testing');<br>payload.attributes.put('Body', 'Test Body of Email');|
| **accc_ApexMessageSendResponse**| wrapper for message send/response |String obj = 'obj';<br>accc_ApexMessageSendResponse response = new accc_ApexMessageSendResponse(obj);<br>String vobj = (String)response.getResponse());<br>Exception excp= response.getException();|
| **accc_ApexBaseMessageSender**| used for sending a message |accc_ApexMessagePayload payload = new accc_ApexMessagePayload();<br>payload.payload = new List<String> { '1', '2', '3'};|
| **accc_VirtualCustomSettings**| a provider to custom settings | accc_VirtualCustomSettings settings = new accc_VirtualCustomSettings();<br><br>if ( settings.useCachingStrategy() ) { Object res=settings.caching('cache-key');<br> // do something...}|
| **accc_SyncAsyncWriter**| a provider to either write data within the same transaction or to Queue it | accc_SyncAsyncWriter writer = new accc_SyncAsyncWriter(listOfSObjects);<br> writer.execute();|

[Next / Examples](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Examples)