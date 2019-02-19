# UXFramework help
This is a list of properties available in framework classes

the p means a value else is Marshalling Property

the ! means mandatory else optional

* UXControl
* * Children

UXControl is the base class of all UX classes

* UXWindow
* * FileName

* UXTable
* * ColumnCount !
* * LineCount !

* UXRow
* * ColumCount !
* * Id ! if is clickable
* * IsSelectable
* * IsClickable
* * BackgroundSelectable ! if IsSelectable
* * BackgroundClickable ! if IsClickable
* * SetUpdate(function) raise when clicked

* UXReadOnlyText
* * Text !

* UXImage
* * Id !
* * ImageFile !
* * ImageWidth
* * ImageHeight

* UXTree
* * IsRoot
* * Nodes


