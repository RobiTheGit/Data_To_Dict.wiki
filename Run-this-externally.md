# Intro

With the way the code works, you need to call this function from inside the file you have this imported in, this prevents us from having to make someone stop the program when they don't want it to run

# How to do this

In your code, firstly you need to import the script with:

```
import Data2Dict
```

Then, to run the code, use:

```
Data2Dict.MakeDict(File, sep1, sep2, OUTPUTVALUE)
```


Where `File` is either already opened, or used as 
```
open("FILENAME", 'r')
```

`sep1` is the separator for person data and `sep2` is the separator for different people, if used with the example, `data.txt`, `sep1` should be `"|"` and `sep2` should be `"\n"`

`OUTPUTVALUE` can be `True` or `False`, this tells it if we want to print the raw output

When it finishes, it returns a variable, `Dict` in the main script, to call it, use 
```
Data2Dict.Dict
```

Look at [Import.py](https://github.com/RobiTheGit/Data_To_Dict/blob/main/Import.py) for the example code

And you should be good to go