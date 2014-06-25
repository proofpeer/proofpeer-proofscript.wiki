Binding names is done via
    
    val <pattern> = 
      <block>

Rebinding names is done via

    <pattern> = 
      <block>

Both execute `<block>` which has to yield exactly one value. This value is matched against `<pattern>`. If the match fails, the statement fails. If the match succeeds, the (re)bindings due to the pattern match are used in the rest of the block in which the statement occurs.

In the case of a rebinding, all bound names must have been previously declared in a previous statement of the same or surrounding block, i.e. they must be in [[linear scope|http://arxiv.org/abs/1007.3023]].

 