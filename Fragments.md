How to create and hook up fragments.

1) Right click on the folder that holds MainActivity.java
2) New -> Fragment -> Fragment(Blank)
3) Replace "BlankFragment" with a meaningful name and "Fragment" at the end.
4) Make sure that "Create layout XML" is checked.
5) Make sure that "Include fragment factory method" and "Include interface callbacks" are UNCHECKED.
6) Press Finish. This creates Fragment in java folder and the layout for this Fragment in /res/layout folder.
7) Go to /res/layout and open your new fragment layout. Go to Design view. Find Component Tree on the bottom left. Right click on "FrameLayout". Click "Convert FrameLayout to ConstraintLayout".
8) Go to java folder and open your new fragment. In imports replace "android.support.v4.app.Fragment" with "android.app.Fragment"
9) You have a working fragment now. To hook it up, please, check MainActivity.java for examples.