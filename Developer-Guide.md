# Basic Functions and Methods 
Maestoso makes heavy use of the [pretty_midi](https://craffel.github.io/pretty-midi/) module to break down MIDI files. Although it uses it's own classes and methods to manipulate MIDI information to better fit the structure of the program. Everything in Maestoso rests inside the `Tracklist ` object. This object stores all the relevant information found within the imported MIDI file. Some of its attr and methods are:
* `Tracklist.PPQN` - this attr stores the PPQN or Pulses per quarter note 
* `Tracklist.ts_changes` - this attr stores a list of pretty_midi time_signature objects and each time_signature objects stores the following attributes: onset time (in seconds), numerator and denominator. The time_signature information can be accessed with the syntax `Tracklist.ts_changes[i].denominator` or `Tracklist.ts_changes[i].numerator` where `i` is the index of the time_signature object 
* `Tracklist.tempo_changes` - this attr stores a list of all pretty_midi tempo objects. Tempo objects are tuples of (time_onset, bpm) 
* `Tracklist.pulse` - this attr stores a list of time onset values (in seconds) of all metrical beats in the MIDI file 
* `Tracklist.accented_beats` - this attr stores a list of onsets for all downbeat values in the MIDI file 
* `Tracklist.track_list` - this attr stores a list of all Instrument objects. 

## Tracklist.track_list 
Tracklist.track_list also initialised as project_tracklist at runtime, is a list of Instrument objects. Instrument objects in Maestoso are very important and some of their attr and methods are:
* `Tracklist.track_list[i].notes` - this attr stores a list of all Note objects within the instrument
* `Tracklist.track_list[i].name` - this attr stores the instrument name 
* `Tracklist.track_list[i].isdrum` - this attr is a bool value that tells whether an instrument is pitch based or percussion based 
* `Tracklist.track_list[i].category` - this attr stores the category of the instrument 
* `Tracklist.track_list[i].active` - this attr returns a bool value that tells whether the user has disabled/enabled the instrument 

## The Note Object
Notes are stored inside the `track_list` attr of `Tracklist ` and some of its methods and attr are:
* `Note.pitch` - this attr stores a midi pitch value
* `Note.start_time`- this attr stores the absolute start time of the note (in seconds)
* `Note.end_time` - this attr stores the absolute end time of the note (in seconds)
* `Note.velocity` - this attr stores the velocity (intensity/dynamics) of the note
* `Note.ts` - this attr stores the instantaneous time signature 
* `Note.note_length` - this attr stores the musical length of the note where 1 = Crotchet, 0.5 = Quaver etc.. 
* `Note.return_duration()` - this method returns the total duration of the note (in seconds)

## Retrieving High Level information 
Maestoso has several in-built functions that allow you to further breakdown tracklists for more relevant information retrieval - you can see them all [here](https://github.com/amanatron/Maestoso/blob/main/tracklist_functions.py). Some of these functions are:
* `find_pitch_range(tracklist)` - this function takes `Tracklist.track_list` as an argument and returns an ordered array of all MIDI pitch values that fall between the max and min pitch values in the MIDI file 
* `create_timecode_hash(tracklist)` - this function again takes `Tracklist.track_list` as an argument and returns a 'polyphonic' time:pitch map of all notes within the tracklist 
* `create_monophonic(timecode_hash)` - this function takes `create_timecode_hash(tracklist)` as it's argument and converts multi-instrumental midi files to monophonic melodies. This function returns a list of Note objects
* `create_chord_list(tracklist,PPQN)` - this function takes two arguments (Tracklist.track_list and PPQN) and returns a list of Chord objects derived from the midi file. The Chord objects hold the following attributes:
* `Chord.name` 
* `Chord.notes`
* `Chord.start_time`
* `Chord.end_time`

# Theme Construction with Maestoso 
Maestoso doesn't offer many built-in methods for drawing images and that is one of the reasons why the current version is a tad bit restrictive when it comes to customization of themes. Although, there are certain syntactical rules that must be following and some guidelines that could be used to make your process easier. 

## Importing Themes
All themes can be imported using the "import theme" option in the filemenu and conversely they can be manually added to the THEMES folder in the main dir. 
## Theme construction Syntax 
Maestoso initialises all themes at startup and therefore it's crucial that all themes use the following commands in their `__init__` method 
1. The init command must take a `tracklist` argument. 
2. The init command must have the following attrs:
   * `self.category`
   * `self.display_name`
   * `self.theme_description`
   * `self.customizable_elements`

***


### `self.category` 
This attr stores a str value of either: 'RHYTHM', 'POLYPHONIC','HARMONY' or 'MONOPHONIC'. 

### `self.display_name`
This attr stores a str value that is used by Maestoso to display the name of your theme in it's widgets. 

### `self.theme_description`
This attr stores a list of two strings: ['Your Description Content','Your Footer'] 

### `self.customizable_elements`
This attr stores a list of all customizable attributes defined in the `__init__` method. To construct a customizable attribute, follow the syntactical guideline described below 

### Creating Customizable Attributes 
Maestoso offers a four widgets that a developer can use to display for customization. These widgets are:
* Entry 
* Colorbox 
* Checkbox 
* Dropdown Menu 

In order to use these elements, an attribute must be assigned to the theme class in its `__init__` method that stores a list with the following index: 
`self.your_customizable_element = [name_of_the_element,WIDGET_TYPE,default_val,....]`
There are four accepted widget types which must be stored in the [1] index of your list as a string: "ENTRY","COLORBOX","DROPDOWN","CHECKBOX". 

The first three elements of the list are the same for all widget types but some widgets have additional elements that must be stored in the correct index values. 
* DROPDOWN: The dropdown widget takes a fourth input which is a list of all values you want the user to interact with during selection. 
* ENTRY: The entry widget takes two extra inputs: index[3] = input range/char limit and index[4] takes the entry type: "str" or "int". If the entry is of type "int" the input range is stored as a tuple of (li,hi) where li = lowest possible input and hi = highest possible input. If the entry is of type "str" the input range value is replaced with a char limit integer value which tells Maestoso to limit the characters users can input. 

## The ANIMATE method 
### All Maestoso themes MUST have an all containing ANIMATE method. The ANIMATE method takes the following arguments:
  `def ANIMATE(self,project_tracklist,PPQN,fps,output_dir,preview,preview_time):` 

* Within the ANIMATE method, the values of all customizable_attributes can be retrieved as this: 
`your_customizable_element = self.your_customizable_element[2]` where any user made any change is stored in exactly the same index as the default_value during initialization. 

* The output_dir command is where all frames must be stored. 

* The frames must be png files and use the naming convention `f'frame_{i}.png'` where i is the image number. 

* The recommended image size is 1280 x 720 but there's no restriction on that front.

* There must be a statement in the code that allows for the function to return at `preview_time if preview == True`.




