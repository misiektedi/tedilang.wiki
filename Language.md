# Basics
Every **tedilang** script must have a `main` block to start executing its code. All code written in **tedilang** should have `.tedi` file extensions.

## Syntax
Every instruction must have a semicolon at the end of each statement (`;`).

# Functions
### `output`

Prints values to the screen:
```tedilang
main {
    output("Hello!");

    let: string x = "Hi!";
    output(x);
}
```

### `input`

Get value from the user:
```tedilang
main {
    let: string x = input("What's your name?");
    output("Your name is: " ~ x);
}
```

### `shell`

Executes shell commands:
```tedilang
main {
    shell("ls -la");
}
```

### `time`

Returns UNIX time:
```tedilang
main {
    output(time());
}
```

### `wait`

Suspends program to specified amount of seconds:
```tedilang
main {
    wait(5);
}
```

### `exit`

Stops program:
```tedilang
main {
    exit();
}
```

# Keywords
### `include`

Includes other `.tedi` source files. All included files are sharing the same runtime context _(so you can use the same variables etc. in all included files)_:
```tedilang
include: "variables";

main {
    output(x);
}
```
When you write e.g. `include: "variables";`, interpreter will look for a file named `variables.tedi` in the same directory as entry file.

### `let`

Declares variable of different types (`int`, `string`):
```tedilang
main {
    let: int x = 16;
    let: string name = "misiektedi";
}
```

`let` also supports calculations `(+, -, *, /, %)` which includes using other variables:
```tedilang
main {
    let: int x = 5 + 5;
    let: int y = 10 + x;
}
```

You can also change the value of existing variables:
```tedilang
main {
    let: int x = 5;
    x = 8;
    x = 10 / x;
    x += 5;
    x -= 2;
}
```

### `if`

Checks a condition and executes a block — if condition isn't true, it executes else block:
```tedilang
main {
    if: 1 > 2 {
        output("This will not run");
    } else {
        output("This will run");
    };
}
```

### `while`

Checks a condition and continues looping while it remains true:
```tedilang
main {
    let: int x = 1;
    
    while: x < 5 {
        output(x);
    };
}
```