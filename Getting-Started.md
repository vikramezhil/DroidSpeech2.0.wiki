This chapter covers the basic setup for using this library.

As a first step, add a dependency to this library to your project. How to do that is described in the [usage](https://github.com/vikramezhil/DroidSpeech2.0#usage) section of this repository. Gradle is the recommended way of using this library as a dependency.

### Initialise Droid Speech 2.0

```kotlin
val dks = Dks(application, supportFragmentManager, object: DksListener {
    override fun onDksLiveSpeechResult(liveSpeechResult: String) {
        Log.d("DKS", "Speech result - $liveSpeechResult")
    }

    override fun onDksFinalSpeechResult(speechResult: String) {
        Log.d("DKS", "Final speech result - $speechResult")
    }

    override fun onDksLiveSpeechFrequency(frequency: Float) {
        Log.d("DKS", "frequency - $frequency")
    }

    override fun onDksLanguagesAvailable(defaultLanguage: String?, supportedLanguages: ArrayList<String>?) {
        Log.d("DKS", "defaultLanguage - $defaultLanguage")
        Log.d("DKS", "supportedLanguages - $supportedLanguages")
    }

    override fun onDksSpeechError(errMsg: String) {
        Log.d("DKS", "errMsg - $errMsg")
    }
})
```

### Start listening

```kotlin
dks.startSpeechRecognition()
```

### Stop listening (or) close speech operations

```kotlin
dks.closeSpeechOperations()
```

### Continuous speech enable (or) disable

By default continuous speech recognition is enabled, if you want to disable it just set the continuous speech recognition status to false.

```kotlin
dks.continuousSpeechRecognition = true
```