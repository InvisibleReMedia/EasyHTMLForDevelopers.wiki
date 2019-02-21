# Project data model

! means a mandatory member

## Project

* name
* FileName !
* MasterPages
* MasterObjects
* Tools
* HTMLObjects
* Files
* Pages

## File : MarshallingHash
* Path !
* FileName !
* Extension (html) !

## Tool : File
* HTML
* CSS
* Javascript
* JavascriptOnLoad

## MasterObject : Tool
* Container !
* ColumnCount !
* LineCount !
* Horizontally
* Vertically
* Objects

## HTMLObjects : MarshallingHash
* HookContainer !
* Tool or MasterObject

## MasterPage : MasterObject
* Meta
