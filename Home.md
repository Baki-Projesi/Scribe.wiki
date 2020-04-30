# Welcome to the Baki-RTT wiki!
### You can learn more about the purpose and origins of this tool [here](http://www.thebakiproject.org/main/digital-tools).

[Link to the application](http://baki-rtt.herokuapp.com/#/) 

_It may take up to ~30s to load, depending on when the app was last used._

## Details about Scribe
The top-level [README](https://github.com/Baki-Projesi/Baki-RTT/blob/develop/README.md) of this repository serves to explain some of the technology decisions behind how this tool works. Each file/component of the application has a description. Developers who are unfamiliar with the project can go there to learn how the internals of the tool work.



As of March 2020, the Reversible-Transcription Tool (Scribe) is purely a client-side React app hosted on [Heroku](https://www.heroku.com/). You can contact Sarah Ketchley (ketchley@uw.edu) for administrative access to the Heroku dashboard. There is no application storage beyond saving the current state of the tool to an archival `.json` file. These files have a consistent structure and are human-readable (with some effort). You can look at a sample one [here](https://github.com/Baki-Projesi/Baki-RTT/blob/develop/src/assets/firstFile.json).

If you're reading this Wiki and are curious about how this tool could potentially be expanded & improved, please read on!

### Design mockups
Early on in the design phase of the tool, our team created mockups showcasing functionality that we thought would be useful for researchers. The tool was designed to line up with our hypothetical [user journey](https://docs.google.com/spreadsheets/d/1QMPnxbuli3PmxPSCWOEmUjh6yin_baN3d8WQRN322wY/edit?usp=sharing). You can view these mockups [here](https://drive.google.com/drive/folders/0B7HBMeoCTnr-c3pXVVlDdG8zVVk?usp=sharing). We encourage developers and researchers to think critically about what they need from the RTT and separate need-to-have features from nice-to-have features. 

## Future Considerations

NOTE: Write unit tests to protect against regressions in functionality before changing any of the internals.

### Upkeep

* **Upgrade to a newer release** — The core text-editing framework powering the RTT is out of date. Upgrading to a newer [release](https://github.com/facebook/draft-js/releases) might fix some existing bugs or open up additional possibilities for transcription.

### Input

* **Support other languages** — The tool currently only supports the transcription of Turkish in Arabic/Latin script, but it is possible to add support for additional languages. One would need to create a different rules file and hook it up to some user selection when they wish to change languages.
* **Add and change language rules** — The current list of rules is not exhaustive and may require additions or changes based on transcribers' needs.
* **Identify which rules are Turkish, Arabic, and Persian** - add another metadata field that records which language the rule is associated with


### Output

* **Create a shared database to publish and save transcriptions** — Finished archives made using the RTT can be uploaded to a website backed by a shared database. Since their standard [JSON](https://www.w3schools.com/whatis/whatis_json.asp) format is compatible with many database systems out of the box, one can easily imagine setting up a website that accepts uploads of users' work.
* **Correct the output for "eyi"** – selecting the rule "eyi" uses the wrong output because "yi" is a valid combination. The tool uses the "yi" transcription rule in the output instead of "eyi." The tool needs to be updated to allow for longer strings that contain rules that are substrings.

#### Example:
* [View all transcriptions](http://www.thebakiproject.org/wp-content/uploads/2020/04/Archives.pdf)
* [Add transcription metadata](http://www.thebakiproject.org/wp-content/uploads/2020/04/Metadata.png)
* [Add transcription metadata (expanded)](http://www.thebakiproject.org/wp-content/uploads/2020/04/Metadata-expanded.png)
* [View lines with notes](http://www.thebakiproject.org/wp-content/uploads/2020/04/Tool-with-notes.png)

### Analysis

* **Identify and apply machine learning opportunities** — The output of the RTT can be considered 'structured' data and is machine-readable. Manuscript images and transcriptions could potentially be analyzed to identify how authors' handwriting, diction, and grammar changes over time.

### Collaboration

* **Introduce authentication to facilitate collaboration** — See the [projects mockup](https://drive.google.com/open?id=0B7HBMeoCTnr-NmI3LUg0SFBOTXM) to get an idea of how finished transcriptions might be discoverable by others.
* **Create a project management system** — Allow transcribers to work on multiple transcriptions projects and save their work to those respective projects.
* **Support offline functionality** — Transcribers do not always have the means of being connected to the internet, especially when working from libraries, so they may need offline functionality once other collaboration features are added.

#### Example
* [View projects, collaborators, and comments](http://www.thebakiproject.org/wp-content/uploads/2020/04/My-Projects.pdf)


### UI Changes
* **Help transcribers read the manuscripts** — Allow transcribers to zoom in and out in the manuscript image viewer so they can transcribe quickly and easily.
* **Highlight option actively selected in the transcription rule dropdown**
* **Add a setting for whether or not the transcriber wants to include line numbers**

#### Example
* [Optimize UI layout](http://www.thebakiproject.org/wp-content/uploads/2020/04/Tool.png)

### Possible Needs
* **Hide the manuscript image viewer** — Transcribers may not need the manuscript image viewer if they are working in a library with an actual paper version of the manuscript. Validate whether or not this is a need. Potentially allow transcribers to hide the manuscript viewer if they don't have a need for it.