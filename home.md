# Trial Guide 
- [[Definitions]]
- [[Comparers]]
- [[Helpers]]

## Trial Template 
``` go 
fn := func(in trial.Input) (interface{}, error) {
    // TODO: setup test case, call routine and return result
    return nil, nil
}
cases := trail.Cases{
    "default": {
        Input:    123,
        Expected: 1,
    },
}
trial.New(fn,cases).Test(t)

```

## Examples 

#### Test an addition function

``` go
func Add(i1, i2 int) int {
  return i1 + i2
}

func TestAdd(t *testing.T) {
  testFn := func(in Input) (interface{}, error) {
    return Add(in.Slice(0).Int(), in.Slice(1).Int()), nil
  }
  cases := trial.Cases{
    "Add two numbers":{
      Input: trial.Args(1,2),
      Expected: 3,
  }
  trial.New(fn, cases).Test(t)
}

  // Output: PASS: "Add two numbers"
```

#### Test string to int conversion

``` go
func TestStrconv_Itoa(t *testing.T)
 testFn := func(in Input) (interface{}, error) {
    return strconv.Itoa(in.Int())
  }

  cases :=trial.Cases{
    "valid int":{
      Input: "12",
      Expected: 12,
    },
    "invalid int": {
      Input: "1abe",
      ShouldErr: true,
    },
  }
  trial.New(fn, cases).Test(t)
}

// Output: PASS: "valid int"
// PASS: "invalid int"
```

#### Test divide method

``` go
func Divide(i1, i2 int) int {
  return i1/i2
}

func TestDivide(t *testing.T) {
  fn := func(in Input) (interface{}, error) {
    return Divide(in.Slice(0).Int(), in.Slice(1).Int()), nil
  }
  cases := trial.Cases{
    "1/1":{
      Input: trial.Args(1,1),
      Expected: 1,
    },
    "6/2": {
      Input: trial.Args(6,2),
      Expected: 1,
    },
    "divide by zero": {
      Input: trial.Args(1,0),
      ShouldPanic: true,
    }
  }
  trial.New(fn, cases).Test(t)
}
// Output: PASS: "1/1"
// FAIL: "6/2"
// PASS: "divide by zero"
```

### test json.Unmarshal 

