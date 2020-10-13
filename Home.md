I assume you have a functional Python 3 installation (https://www.python.org/downloads/) and a command line. The code should be fully portable between Windows/Linux/Mac. It was tested against Python 3.8, less recent Pythons might also work.

## Instructions for use

Workflow, for a single batch of marking:

1. Run <code>pdf-marker.py</code>.
     - You may need to <code>pip install -r requirements.txt</code>.
     - You may need to install Poppler. Poppler is a requirement of Python's pdf2image package, but _Poppler itself must be installed separately_ i.e. pip can't install Poppler for you. See the [pdf2image installation instructions](https://pypi.org/project/pdf2image/) for how to get Poppler.
2. Navigate as prompted to the folder containing your raw scripts. 
   - There should be precisely one pdf script per candidate.
   - Loading scripts will create the subfolder <code>./_pdf-marker-internal/</code> where the program keeps all its internal data. Leave that folder alone!
   - Loading the scripts in takes some time, but it only has to be done once. It does not need to be repeated if you close the pdf-marker and later         re-open it. Once the scripts are loaded in and you start marking, your current page will always be remembered.  
   - Any error messages will be shown on the command line. 
4. Annotate your pdfs - see below for annotation controls.
5. Press "Output scripts", and choose your output dir.
   - New outputs are generated for all scripts whenever 'output scripts' is pressed.

Optional: Before step 2, place a file called <code>fullmarks.json</code> in the same folder as your scripts. This file contains your mark scheme in a json format; when present it enables extra features related to marking and automated tallying/checking.
See below for details.

### More complicated use cases
  - If extra candidates need to be added mid-way through marking, simply place their pdfs into the same scripts folder, and use the "Input Scripts" button to reload the folder. Your existing work will not be overwritten.
  - You can work through multiple independent sets of marking. Use the "Input Scripts" button to switch between the directories in which your sets of scripts are stored. 
  - If there are multiple markers (e.g. one for each question) just pass the scripts dir, including <code>./_pdf-marker-internal/</code>, manually between markers as appropriate. 

## Annotation controls

All annotations are made in red. 

- Change page using D (forwards) and A (backwards)
  - Hold shift to skip to the next/previous candidate. Hold control to skip 5 pages or 5 candidates.
- Left mouse adds a circle, click again to increase its size.
- Right mouse adds the word 'justify'.
- Use a stylus to draw or write onto the page.
- Right mouse is used to remove annotations, by clicking on them,
  - including those made with a stylus! Each 'connected' use of the stylus is treated as a single annotation.
- Press C to clear all annotations from the current page.

## Using mark schemes, and checking

When a valid <code>fullmarks.json</code> file is present, additional features are enabled.
A margin appears on each page, into which part-marks can be recorded.
Within the margin there are different controls:
- Use the left mouse to add/increase part-marks, right mouse to add a zero mark, right mouse to decrease/remove part-marks.
  - Use <code>shift</code> to add/remove in multiples of 5.
- Use middle mouse to place tally points, right mouse to remove them.
  - Each tally point automatically adds up all part-marks awarded since the previous tally point. 

***The important bit:** Part-marks will now be checked against the mark scheme, to ensure that:*
1. *the correct number of questions are marked per script;*
2. *the correct number of parts are marked per question;* 
3. *no part-mark exceeds the available total for the corresponding part-question;*
4. *all pages have been marked.*

*When you click 'Output scripts', each script will be checked against the above criteria.
If they do not all pass, you will automatically be taken to the first script that does not pass.
If they do all pass, the annotated pdfs will be output, alongside various csv files containing candidate marks, part-marks and other useful information.*

Part-marks must be entered into the margin in the correct order. 
Precisely one tally point is expected for each question in the mark scheme, after all its part-marks.
In between tally points, the number of times that part-marks are awarded should match the number of parts of the corresponding question.

- Use the S key to add a vertical strike through a page, to indicate that all work on this page was marked. Press again to remove.
- Use the W key to jump to the first candidate on which the checking currently fails. There will be a message explaining the reason.

When there is space on the screen (i.e. if your screen is not in portrait mode), 
text will display the current status of the current candidates marks, against the above criteria.
If the checks do not pass, a message will explain why not.

Mouse buttons 4 and 5 can be used to add forwards/backwards arrows, to indicate if work is marked out of order (right mouse to remove).

### Json format for mark schemes

The json format required for the mark scheme is best illustrated by example.
The example in the repository has the structure:
```
[
	["a.i 2", "a.ii 1", "b 5"],
	[". 2"],	
	["a 2", "b 3"]
]
```
This corresponds to 3 questions, one per line.
- Q1 has three parts: a.i, a.ii and b, with part-marks 2, 1 and 5 available respectively.
- Q2 has one part and has 2 marks available (you might think of this as "no" parts).
- Q3 has two parts: a and b, with 2 and 3 marks available respectively.

Each part question must be in the form <code>"xyz n"</code> where <code>xyz</code> is the name of the sub-part (no whitespaces allowed) and <code>n</code> is the number of marks available.
Note that the final question does *not* have a comma at the end of its line, but all other questions do - json is fussy.
Formally: its a json list of lists of strings, top level index is the question number, second level index is question part, each string describes a part-question as explained above.

## Troubleshooting

Report bugs to the this repository, for anything non-trivial please attach the <code>pdf-marker.log</code> file.

To restart the process for a single candidate, close pdf-marker, go into <code>./_pdfmarker-internal/</code> and delete the subfolder corresponding to the candidate.
Then run pdf-marker and load in the scripts again - existing work is not overwritten, but the deleted folder will be regenerated into a clean unannotated copy.
To fully restart the process delete the whole <code>./_pdfmarker-internal/</code> folder. 


