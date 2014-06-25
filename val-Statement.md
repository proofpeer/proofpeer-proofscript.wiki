    val <pattern> = 
      <block>

This executes `<block>` which has to yield exactly one value. This value is matched against `<pattern>`. If the match fails, the statement fails. If the match succeeds, the bindings due to the pattern match are used in the rest of the block in which the statement occurs.


 