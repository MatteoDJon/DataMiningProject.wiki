ECG analyser is an application that allow the user to perform an arrhythmia detection task's on a set of ECG. The application show an interactive image representation of the ecg signal with a correlated description for each beat of the AAMI class in which the beat belongs.

When the application has launched the system show to the user the commands available in the system:
* !quit - quit the application
* !ecg_predict - analyse a specific ecg signal chosen by the user

If the user type the command "!ecg_predict" the system shows to him the list of ecg signals stored in the application ( note: to upload a new ecg signal in the application simply add the .csv and .txt files of the new signal in the specific path shown by the system ). Then the user can choose one of the signals by typing its name and the system will perform an arrhythmia detection task, to analyse the ecg wave and classify each of its beats in one of the four AAMI classes: 

* **N** - normal beat
* **SVEB** - supraventricular ectopic beat
* **VEB** - ventricular ectopic beat 
* **F** - fusion beat 

Note that ECG Analyser will not provide a class "Q" ( Unknown beat ) beat, since that all the papers in literature analysed to construct the system suggest to not consider it, since is almost not present in any ecg signal.

