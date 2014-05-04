The syntax module transforms a string into `Preterm`s and `Pretype`s which are then transformed via type inference into `Term`s and `Type`s (see [[The Logical Kernel]] for details on `Term` and `Type`).

Here is the Scala definition for `Pretype`:

    sealed trait Pretype
    object Pretype {
      case object PTyUniverse extends Pretype
      case object PTyProp extends Pretype
      case class PTyFun(domain : Pretype, range : Pretype) extends Pretype
      case object PTyAny extends Pretype
      case class PTyVar(n : Integer) extends Pretype 
    }

And here is the Scala definition for `Preterm`:

    sealed trait Preterm { def typeOf : Pretype }
    object Preterm {
      case class PTmTyping(tm : Preterm, typeOf : Pretype) extends Preterm
      case class PTmName(name : Name, typeOf : Pretype) extends Preterm
      case class PTmAbs(x : IndexedName, ty : Pretype, body : Preterm, body_ty : Pretype) extends Preterm {
        def typeOf = Pretype.PTyFun(ty, body_ty)
      }
      case class PTmComb(f : Preterm, x : Preterm, higherorder : Option[Boolean], typeOf : Pretype) extends Preterm
      case class PTmError(reason : String) extends Preterm {
        def typeOf = Pretype.PTyAny
      }