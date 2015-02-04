Here are all the places we have to modify if we want to change the size of the play field.
All of them need to have the same value.
Also, while the Marker Tracking supports a rectangular play field, the Unity expects it to be squared.

* Unity: **HomographyHelper.cs** -> playfieldSize
* Marker Tracking: **Common.cpp** -> courtWidth, courtHeight