# barcat - concatenate texts with graph to visualize values

Visualizes relative sizes of values read from input (parameters, file(s) or STDIN). Contents are concatenated similar to cat, but numbers are reformatted and a bar graph is appended to each line.

Don't worry, barcat does not drink and divide. It can has various options for input and output (re)formatting, but remains limited to one-dimensional charts. For more complex graphing needs you'll need a larger animal like gnuplot.

## Examples

### Draw a sine wave:

    seq 30 | awk '{print sin($1/10)}' | barcat
