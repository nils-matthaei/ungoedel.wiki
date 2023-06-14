# The Idea
In general the reversing our function to get back from a Gödel number to a Turing machine is not complicated: The input binary number is analyzed character by character to reconstruct the original transitions in order from top left to bottom right.

However, a binary number representing an encoded Turing machine always follows certain rules. If the program detects that the input binary number does not follow one of there rules it discards the Turing machine and returns `invalid`.

### So what are these rules?
* The number is binary and therefore only contains ones and zeroes. 
* The number always has to start with a 1 and end with a 0.
* There can never be a chain of zeroes longer than 4.

Not that we clarified the rules we can start analyzing our number. 

# The analysis
In this section it is assumed that the code got a valid Gödel number as an input.

To analyze the number it is first broken down into an array of single digits. While looking at a digit we have to somehow know if at the moment we are analyzing a _state_, a _symbol_ or a _direction_ encoding, this is simply done via pattern matching. Because we assumed the number to be valid, it has to start with the encoding of a _state_.

## State
```rust
            Mode::State => {
                if character == '1' {
                    state += 1;
                } else if character == '0' {
                    mode = Mode::Symbol;
                } else {...}
            }
```
In Mode::State we simply count the amount of ones representing the state by increasing `state` variable. As soon as we have found a zero we know that the encoding of the _state_ is over and an encoded _symbol_ follows. So we switch to Mode::Symbol and continue on.

## Symbol
```rust
            Mode::Symbol => {
                if character == '0' {
                    symbol += 1;
                    if symbol > 4 {
                        valid = false;
                        break;
                    }
                } else if character == '1' {
                    mode = Mode::Direction;
                } else{...}
            }
```
Mode::Symbol works basically the same as Mode:State, with the exception that we don't allow more than 4 zeroes to follow each other, because this brakes the rules. The difference here is, that we now change mode if a one is read. This means we have reached the _direction_ encoding.

## Direction
```rust
            Mode::Direction => {
                if character == '1' {
                    direction += 1;
                    if direction > 3 {
                        valid = false;
                        break;
                    }
                } else if character == '0' {
                    turing_machine.push(build_transition(state, symbol, direction));
                    ...
                    mode = Mode::State;
                } else{...}
            }
```
In Mode::Direction once again just by counting the ones it is determined which _direction_ was encoded in the following section and if a 0 is read we know that the end of the encoding was reached. Next we need to go back to Mode::State. However before this is done we collect the data of the last decoded transition and push it into a vector storing all our transitions. This vector represents our decoded Turing machine.

The rest of the code basically just takes the `turing_machine` vector and prints it's components inside a Turing table.