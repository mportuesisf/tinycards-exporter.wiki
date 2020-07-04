# TinyCards Exporter

Duolingo is shutting down the TinyCards flashcard app in September 2020.  They have provided a "Drive-Thru portal" to download all of your TinyCards (and Duolingo) data, but unfortunately the export data isn't in a format that is easily imported into other flashcard apps.

In my case, I wanted to move my card decks into [Anki](https://apps.ankiweb.net/).  I created this script to convert the TinyCards export into a "flat" CSV file that Anki, and likely most other flashcard apps can process as an import.

For more information about the TinyCards shutdown and how to export your data,
see the [announcement on the TinyCards website](https://support.duolingo.com/hc/en-us/articles/360043909772-Tinycards-Announcement).

## Downloading the App
 * [TinyCards Exporter Windows EXE download (version 1.0.1)](dist/tcexport-gui.exe "Windows 10 download")

Currently, the app is available for Windows 10.  On other platforms, if you are comfortable running Python scripts you can [clone the github repo](https://github.com/mportuesisf/tinycards-exporter) and run the script directly.

Because it is not a signed binary, Windows will warn you that the app is potentially dangerous.  You will need to override the security warning by clicking "Run Anyway" in order to run the app.  If this makes you uncomfortable, you can run it in [Windows Sandbox](https://www.pcmag.com/how-to/how-to-safely-run-software-with-windows-10-sandbox) if you have Windows 10 Pro or Enterprise editions.

## Before You Begin

First, obtain a copy of your TinyCards data through [Duolingo's Drive-Thru Portal](https://drive-thru.duolingo.com/). If you need instructions, their [announcement page](https://support.duolingo.com/hc/en-us/articles/360043909772-Tinycards-Announcement) has a step-by-step how-to.

## Using the App
After downloading the app, double-click the desktop icon to launch.

![Launch icon from Desktop](images/fig_1.jpg)

The application window appears.  At the **Input file:** blank, click the **Choose...** button to locate the TinyCards export file.

![Main application window](images/fig_2.jpg)

A file browser appears. Navigate to the folder containing your TinyCards export.  Choose the `decks.csv` file in that folder.

![File chooser](images/fig_3.jpg)

Near the **Output file:** blank, click the **Choose...** button.  Enter or choose a file to hold the results of the conversion.

Once you have selected input and output files, Click the **Convert** button to perform the conversion.

![Convert button](images/fig_4.jpg)

The application converts the files and notifies you when the conversion is complete.

![Conversion complete](images/fig_5.jpg)

## About the conversion

The output file is written in CSV format and contains the cards from all your TinyCards decks.  You can import this file into Anki or another flashcard app of your choice.

 * Column 1 contains the card front.
 * Column 2 contains the card back.
 * Column 3 is a tag, formed from the title of the TinyCards deck this card belonged to.

Cards with images or audio are not supported.  Also, if a card has additional "facts" attached, the facts are not transferred over.

## Version History

 * 1.0.1 (04-July-2020): Fix issue with cards that contain the text "Front" and "Back" in the card face.  These lines were omitted in the converted output.
 * 1.0: Original release.
