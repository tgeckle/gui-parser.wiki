#Definition

The grammar of the accepted input for the parser is defined as follows:

    gui ::=
        Window STRING '(' NUMBER ',' NUMBER ')' layout widgets End '.'

    layout ::=
        Layout layout_type ':'

    layout_type ::=
        Flow |
        Grid '(' NUMBER ',' NUMBER [',' NUMBER ',' NUMBER] ')'

    widgets ::=
        widget widgets |
        widget

    widget ::=
        Button STRING ';' |
        Group radio_buttons End ';' |
        Label STRING ';' |
        Panel layout widgets End ';' |
        Textfield NUMBER ';'

    radio_buttons ::=
        radio_button radio_buttons |
        radio_button

    radio_button ::=
        Radio STRING ';'

#Examples
Below are three examples of acceptable input for the GUI parser.

##Example 1
	WINDOW "Calculator" (200, 200) Layout Flow:
	  Textfield 20;
	  Panel Layout Grid(4, 3, 5, 5):
	    Button "7";
	    Button "8";
	    Button "9";
	    Button "4";
	    Button "5";
	    Button "6";
	    Button "1";
	    Button "2";
	    Button "3";
	    Label "";
	    Button "0";
	  End;
	End.

##Example 2
The indentations seen in Ex.1 are purely for the sake of readability. An input like the following with no indentations is still legal and acceptable. 

	Window "Currency Converter" (300, 300) Layout Flow: 
	Button "Convert To $"; 
	Textfield 20; 
	Group 
	Radio "Indian Rupees"; 
	Radio "Chinese Renminbi";  
	End;	
	Panel Layout Grid(4, 3, 5, 5): 
	Button "7"; 
	Button "8"; 
	Button "9"; 
	Button "4"; 
	Button "5"; 
	Button "6"; 
	Button "1"; 
	Button "2"; 
	Button "3"; 
	Label ""; 
	Button "0";  
	End; 
	End.

#Example 3
	Window "Thermostat" (280, 200) Layout Flow:
	Panel Layout Grid (2, 1, 5, 5):
	Label "Current Temperature:";
	Textfield 20;
	End;
	Panel Layout Grid (3, 2, 2, 0):
	Group
	Radio "Heat";
	Radio "Cool";
	Radio "Fan";
	Radio "Off";
	End;
	Button "Raise Temp";
	Button "Lower Temp";
	End;
	End.