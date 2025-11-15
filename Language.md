# Basics
Every **tedilang** script must have a `main` block to start executing its code.

## Syntax
Every instruction must have a semicolon at the end of each statement (`;`).

# Functions
### `output`

Prints values to the screen:
```tedilang
main {
    output("Hello!");

    let: string x = "misiektedi";
    output(x);
}
```

### `input`

Get value from the user:
```tedilang
main {
    let: string x = input("Hello!");
    output(x);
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
### `let`

Declares variable of different types (`int`, `string`):
```tedilang
main {
    let: int x = 16;
    let: string name = "misiektedi";
}
```

`let` also supports calculations `(+, -, *, /)` which includes using other variables:
```tedilang
main {
    let: int x = 5 + 5;
    let: int y = 10 + x;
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