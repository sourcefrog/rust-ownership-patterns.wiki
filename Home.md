_I'm working this out as I go - these might be bad advice._

## Passing an object out of a struct, when you finish it

   * eg a `finish` method that wants to return a member
   * the `finish` method should have `(self: T)` not `(self: &mut T)` to indicate that it will take (and consume) `T`
   * this implicitly prevents `self` being used again afterwards