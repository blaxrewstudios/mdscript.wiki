### [ReferenceFile](ReferenceFile).Import

public string **Import(string filePath);**

#### Parameters
Name | Description
---- | -----------
filePath | The full file path to the mdscript file

#### Returns
**string** The referenced object. Has to start with a _ or with an a-z upper or lower case. The next letters are alowed to be digits additional to the first pattern.

#### Description
References to another .mds or rather .mdscript file.

***accessname** = ReferenceFile.Import("**C:/Users/Admin/Desktop/...**");*