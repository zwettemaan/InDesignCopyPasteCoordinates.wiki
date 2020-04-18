# Copy/Paste Coordinates For Adobe® InDesign®
```
CopyCoordinates.jsx
PasteCoordinates.jsx
PasteSameReferencePointCoordinates.jsx
```

A set of scripts for Adobe® InDesign®

These were first shown during the <a href="https://creativeproweek.com/session/creativewow-sneak-peeks-creative-developers/">CreativeWOW!</a> session at the <a href="https://creativeproweek.com/">CreativeProWeek 2019</a> in Seattle.

At Rorohiko, we make a living automating creative workflows, large and small. These scripts are a free sample of our work.

If your workflow is hampered by boring or repetitive tasks, inquire at

<a href="mailto:sales@rorohiko.com:">sales@rorohiko.com</a>

The solutions we create for our customers repay for themselves within weeks or months.

## Download Link

https://github.com/zwettemaan/InDesignCopyPasteCoordinates/archive/master.zip

Installation instructions can be found in the README.md text file inside the .zip file as well as further below on this web page.

## Using The Scripts

Select a single page item, and with the page item still selected, run the `CopyCoordinates.jsx` script. It will copy the coordinates of the page item, ready to be pasted back in.

You can then select another page item, and paste the coordinates ‘into’ that page item.

This script uses the current reference point settings. This is managed via the little ‘square’ with 9 dots which will be visible most of the time in the upper-left-hand-corner of the InDesign window.

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/diamond.png" width="300">

By selecting one of these 9 dots, you can determine what coordinate will be copied or pasted: top-left, top-middle, top-right, middle-left, center, middle-right, etc…

The `PasteCoordinates.jsx` script can paste these coordinates.

In-between copying and pasting, you may change the selected reference point by selecting another one of the 9 points.

Doing so makes it is possible to copy one corner from a page item, then paste it into another corner of the same, or another page item.

The `PasteSameReferencePointCoordinates.jsx` script is similar, but it will ignore the current reference point settings when pasting.

E.g. if you copy the top-left corner, this variant of the `Paste….jsx` script will paste back in the top-left corner, even if a different reference point is currently selected amongst the 9 reference points.

To make this set of scripts efficient to use, it is highly recommended that you set up some keyboard shortcuts from them.

Use the _Edit – Keyboard Shortcuts…_ menu item

You can leave the _[Default]_ set selected, or you can create a new one. If you leave _[Default]_ selected, InDesign will automatically create a new set for you when it needs to.

Select the product area _Scripts_.

Find the `CopyCoordinates.jsx` script, and assign a shortcut key (I use _Ctrl-Shift-C_)

Find the `PasteCoordinates.jsx` script, and assign a shortcut key (I use _Ctrl-Shift-V_)

Find the `PasteSameReferencePointCoordinates.jsx` script, and assign a shortcut key (I use _Ctrl-Alt-Shift-V_ or _Crtl-Opt-Shift-V_)

Close the dialogs.

Now, copying and pasting coordinates becomes very easy and quick to do by means of the keyboard shortcuts.

## Installing the scripts

Start Adobe® InDesign®.

Make the _Scripts Panel_ show up (use the _Window – Utilities – Scripts_ menu).

Right-click or Option-Click the line that says _User_.

Select _Reveal in Finder_ or _Reveal in Explorer_ from the contextual menu.

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/reveal.png" width="300">

A folder/directory window _Scripts_ should show up.

**Important**: Double-click the subfolder _Scripts Panel_ so it opens.

Drag the three script file icons
```
CopyCoordinates.jsx
PasteCoordinates.jsx
PasteSameReferencePointCoordinates.jsx
```

into this _Scripts Panel_ folder.

Make sure to drag into _Scripts Panel_ and not into _Scripts_.

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/scriptspaneldir.png" width="300">

Switch back to InDesign. The scripts should now be listed ‘inside’ the _User_ entry on the _Scripts_ Panel.

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/scriptspanel.png" width="300">

Select the _Edit – Keyboard Shortcuts…_ menu item.

Click _New Set_ on the right.

Name the set any way you like (e.g. _CopyPasteCoordinatesSet_).

Select Product Area _Scripts_.

Scroll until you see the three scripts listed (probably way down at the end).

Click _User: CopyCoordinates.jsx_

Click in the _New Shortcut:_ field

Hit the three keys _Ctrl-Shift-C_ simultaneously

Click _Assign_

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/shortcuts.png" width="300">

Click _User: PasteCoordinates.jsx_

Click in the _New Shortcut:_ field

Hit the three keys _Ctrl-Shift-V_ simultaneously

Click _Assign_

Click _User: PasteSameReferencePointCoordinates.jsx_

Click in the _New Shortcut:_ field

Hit the four keys _Ctrl-Opt-Shift-V_ (or _Ctrl-Alt-Shift-V_) simultaneously

Click _Assign_

Click _OK_

Close and re-open the _Scripts_ Panel to make the shortcuts be shown on the panel.

<img src="https://github.com/zwettemaan/InDesignCopyPasteCoordinates/wiki/images/keysassigned.png" width="300">