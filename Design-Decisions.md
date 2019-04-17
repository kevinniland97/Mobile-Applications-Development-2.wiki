Aesthetically, the app is laid out in a logical manner. The user first enters their input. They then load all languages into the picker, and subsequently pick the language they wish to their text into. They can then press Translate to translate the text. **An important thing to note is that once the user translates their text, this translation is saved to a Mongo database.**

 While I could discuss every design choice I made for the application, I've decided to only discuss the most important ones below:

### LoadLanguages
This function has gone through a few iterations. At first, this function was being called in the EntText_TextChanged function. However, since it was being called every time the user entered text, this method slowed the application dramatically. I then tried several methods to have the method be called automatically once the application started (as documented on the [Problems Encountered and Appropriate Solutions](https://github.com/kevinniland97/Mobile-Applications-Development-2/wiki/Problems-Encountered-and-Appropriate-Solutions) page), however none of these seemed to work.

In the end, I decided to just use a button click to retrieve all languages. The only caveat is that the user must have entered some sort of input first, as the source language is a required parameter in the method that retrieves all available languages.

### EntText_TextChanged
This function detects the source language the user is typing/talking in. It passes the text stored in the entry box into the detect source language function. The way the EntText_TextChanged is setup allows for the source language to be detected dynamically, without any action on the behalf of the user. 

### BtnTranslate_Clicked
This function translates the entered text. It passes in the entered text and the chosen language into the translate language function. This function also establishes a connection to a Mongo database and it's accompanying collection. Once the text has been translated, the translation is inserted into the database.

### BtnReadFile_Clicked
This function simply reads in a file from anywhere on the user's device using the plugin FilePicker. Once the file has been read-in, the contents of the file are displayed in the entry box. 

### SpeechToText 
This function takes in one argument (the spoken input by the user) and displays it in the entry box.

### BtnRecordVoice_Clicked
This function calls the startSpeechToText function from the iVoiceRecognition interface.