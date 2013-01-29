You can use multiline-string with shorter key strokes by following template.

1. Go to **'Windows > Preference > Java > Editor > Templates'** menu.
2. Click **'New'** button.

    [[images/eclipse_templates.png]]
3. Fill forms
    - Name : ms (or what ever you want)
    - Pattern

            ${:import('org.adrianwalker.multilinestring.Multiline')}
            /**
            
            */
            @Multiline  String ${varName}${cursor};

    [[images/eclipse_new_template.png]]

You can use the template on Java Editor by typing 'ms' and 'Ctrl+Space',
