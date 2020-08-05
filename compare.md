## Usage

Check the result of a certain value

    checkgender
    compare LASTRESULT 0x0
    if 0x1 goto 0x81EC3DA
    compare LASTRESULT 0x1
    if 0x1 goto 0x81EC434
    end

## Parameters

* ```property``` The property to compare the value of
* ```value``` The expected value on which to execute code to

## Explaination

In this example `checkgender` returns a boolean value. We can listen to this value using `LASTRESULT`. When we pass `LASTRESULT` as the `compare` argument we can execute certain code based on the actual value of `LASTRESULT`, much like a regular switch-statement. Depending on whether or not the value is zero or one, we move object `0x1` to a different location.