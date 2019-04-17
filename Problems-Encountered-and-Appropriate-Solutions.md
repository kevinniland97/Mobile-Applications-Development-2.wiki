While all features of the application work, some don't work in the way that I would have preferred them to. These are documented below.

## LoadLanguages function
I had a few problems getting this to work the way I intended it to. At first, I had the code that loaded the languages into the picker in the TranslatorPage constructor, however this soon stopped working for whatever reason. I then created a separate function for this functionality. Through research online, it was advised to make this method static and then call it in the TranslatorPage constructor. However, due to the way the method is written, it cannot be made static as `lblSourceLanguage.Text` could be different every time - therefore, rendering this method useless.

I then tried to use [TaskFactory.StartNew](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskfactory.startnew?view=netframework-4.7.2), as suggested by [Aaron Hannon](https://github.com/aaronhannon). This method would allow the method to run in the background, allowing the user to use the application normally while waiting for the languages to load into the picker. [TRY AGAIN] This didn't work either, although I suspect I might not have been doing it the correct way (code for this has been commented out).

In the end, I decided to load the languages to using a simple button click. The languages will be loaded into the picker once the user has entered a piece of text, read in a file, or used to speech-to-text to provide text.

## EntText_Changed
At first, I was calling the LoadLanguages function in this function. However, due to the nature of a TextChangedEvent, the LoadLanguage function was being called every time the user would type. This would cause massive hits to performance and would slow down the application dramatically. Please refer to the **LoadLanguages** section to see methods to avoid this.

## Displaying collection in actual application
Due to time constraints and starting on this functionality too close to the deadline, I was unable get the collection from MLab displaying in the application itself. I've subsequently removed the History page.