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
* **TextToCall (Bonus)** - Use TextToSpeech to obtain speech WAV file and play the WAV file through Twilio in a phone call.