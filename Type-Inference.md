The syntax module transforms a string into `Preterm`s and `Pretype`s which are then transformed via type inference into `Term`s and `Type`s (see [[The Logical Kernel]] for details on `Term` and `Type`).

Here are the Scala definitions for `Preterm`s and `Pretype`:

    sealed trait Pretype
    object Pretype {
      case object PTyUniverse extends Pretype
      case object PTyProp extends Pretype
      case class PTyFun(domain : Pretype, range : Pretype) extends Pretype
      case object PTyAny extends Pretype
      case class PTyVar(n : Integer) extends Pretype // type variables are only used during type inference
