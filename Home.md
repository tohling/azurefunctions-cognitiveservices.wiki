This repo contains Azure Functions that uses the following Microsoft Cognitive Services Bindings:

# Vision API
* **ImageToTextInterpreter** - Extract text within image.
* **ImageAnalyzer** - Extract properties from image. e.g. color, face, age, description and captions such as "a close up of child looking at a camera".
* **ImageAnalyzerInDomain (celebrities, landmark)**- Derive the celebrity or landmark in the image.
* **ImageDescriber** - Describe the image, e.g. "Satya Nadella wearing a suit and tie"
* **ImageTagger** - Tag items in an image, e.g. chair, table, cup, and etc.
* **ThumbnailGenerator** - Generate thumbnail from image given width and height.
* **HandwritingInterpreter** - Interpret text from an image that has handwriting.
# Emotion API
* **EmotionAnalyzer** - Analyze if the person in the image is happy, angry, and etc.
# Bing Speech API
* **SpeechToText** - Convert speech to text.
* **TextToSpeech** - Convert text to speech.
* **TextToCall (Bonus)** - Use TextToSpeech to obtain speech WAV file and play the WAV file in a phone call using Twilio.


# App Settings
You will need to add the following app settings in your Function App to use the Functions in this repo.
* **AzureWebJobsStorage** - Azure Storage account.
* **SpeechConnectionString** - Azure Storage account to store speech files when using Bing Speech APIs.  Can be the same value as AzureWebJobsStorage.
* **VisionSubscriptionKey** - Used for calling the Vision APIs.
* **SpeechSubscriptionKey** - Used for calling the Bing Speech APIs.
* **EmotionSubscriptionKey** - Used for calling the Emotion API.
* **TwilioAccountSid** - Twilio account id.
* **TwilioAuthToken** - Twilio auth token.
**AzureWebJobs_ExtensionsPath** - `d:\home\customExt` (This is the path to the binding extension binaries).  Here are the steps to obtain the binaries:

  Step 1: Clone the repo [WebJobsExtensionSamples](https://github.com/tohling/WebJobsExtensionSamples)
  
  Step 2: Open the solution in VS2017
  
  Step 3: Build the solution
  
  Step 4: Navigate to the folder `..\CognitiveServicesExtension\bin\Debug`
  
  Step 5: Copy and paste all the contents of this folder to your Function App's directory `d:\home\customExt`
  
  Step 6: Restart the Function App