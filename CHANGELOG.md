# SyncStream ADJD - Releases

## v1.5.1 - 2026-12-29

- Hand gestures (Leap Motion): a hold ring now shows on the cursor. While the thumb and the index finger stay together, a ring fills around the cursor. Let go before the ring is full and it is a select, with the tick. Keep holding until the ring is full and the plus appears; opening the fingers then zooms in
- Hand gestures: pointing no longer arms the zoom. Before, a hand that only pointed, with its thumb folded beside the finger, could show the plus or the minus without any pinch, and the next small movement of the thumb zoomed in or out. The plus now needs a real pinch. The minus needs the thumb held out, away from the hand, with the thumb and the index wide and still until the ring is full
- Hand gestures: the zoom takes a little longer to arm, about 0.8 second instead of 0.5. A pinch let go within that time is a select
- Hand gestures: a quick pinch while the minus shows is a select. The zoom out it began is taken back and the size stays as it was. A quick pinch soon after a zoom in is a select too. To zoom in again, bring the fingers together for about a third of a second and open them
- The cursor, the swipe left and right and the page that follows the open palm up and down are as they were
- Pillar Motion: Release Brakes now sends LSBRK. It sent RSBRK before
- The Report notes each time the zoom was not armed because the hand was only pointing

## v1.5.0 - 2026-12-28

- Hand gestures (Leap Motion): the page now follows the open palm. Move the open palm up and the page moves down with it, as far as the hand goes; move the palm down and the page moves back up. The page starts to move as soon as the hand does and glides after it, the way the zoom follows the fingers
- Hand gestures: bringing the hand back to where it started moves nothing. Stroke the same way again to go further. To go the other way, hold the hand still for a moment and then stroke the other way
- Hand gestures: a slow, short stroke of the palm is followed as well as a fast, long one. Before, a stroke had to be fast and long to count, it was answered only after it had ended, and the page then moved most of a screen at once
- Documents still turn one page for each stroke of the palm, and now turn while the hand is moving instead of after it has stopped. A zoomed picture or page moves its view with the palm
- The swipe left and right, the quick pinch that selects, the pinch zoom and the cursor are as they were
- The Report lists each stroke of the palm that the page followed, with its direction and its length

## v1.4.9 - 2026-12-25

- Hand gestures (Leap Motion): selecting is now a quick pinch. Point at a button or a link, tap the thumb and the index finger together and let go. It is clicked where the cursor stood before the fingers closed, and a tick shows on the cursor. The select reads the same finger movement as the zoom
- Hand gestures: the push toward the screen no longer selects, and its drag and double push go with it. A hand moving toward the screen does nothing. Scrolling stays on the open palm moved up or down, and zooming on the pinch
- Hand gestures: a closed fist moved up no longer goes Home, and a closed fist moved down no longer opens All Pages. What is on the screen stays there. A fist held still pauses a film and opening the hand plays it, as before
- The pinch zoom is as it was: hold the pinch until the plus shows on the cursor and open the fingers to zoom in; hold the thumb and the index wide until the minus shows and pinch in to zoom out. A pinch held that long is a zoom and never a select
- Cursor calibration takes each point from a finger held still on the target
- Hand gestures: the open palm moved up or down is now read by the shape of the hand as well as by the count of its fingers. A fast stroke no longer goes unanswered when the sensor loses the fingers for a moment while the hand moves. The swipe left and right is as it was
- Websites: a scroll made by hand glides in many small steps, one on every frame, like the zoom. Before, the page jumped a third of the way at once and then moved in uneven steps
- The Report lists every palm stroke that was not taken as a scroll or a page turn, with the reason
- Ticker Control: a Font box over the Live Message settings. System Font follows the font chosen for the software; or choose one of the fonts in the list. The text on the Ticker LED and on the preview is shown in the font chosen, and the choice is kept
- Kinetic Pillar Control: Scene Setup, beside Reset. Put the links, pictures or films on the pillars, open Scene Setup, choose Scene 1, 2 or 3 and tap Save Pillars To Scene. A tap on that scene later sends its motion and puts the saved content back on the pillars. Clear Scene makes it a motion-only scene again; a scene with nothing saved sends its motion only, as before
- Kinetic Pillar Control: each scene has a Run Time in Scene Setup, set in steps of five seconds and one minute, or Off. When the run time ends the stop command is sent once: the pillars finish their turn and stop, and the content stays on the pillars. It also works with the Kinetic screen closed. A stop given by hand ends the run time
- The software has its own application icon on the program, its window and the taskbar
- Arabic: a button or a box could, rarely, show the words of the one beside it for a moment (seen on the Search box of Kinetic Pillar Control). Fixed
- The Report lists every select made by hand with what it landed on, and every quick pinch that selected nothing with the reason

## v1.4.8 - 2026-12-23

- With the network's proxy switched on in Windows, every PC keeps its content. The calls from each PC to the content server now go straight to that PC and never to the proxy. Before, the proxy answered them with its sign-in page and no PC received its pages, pictures or films until the proxy was switched off. It works the same by computer name and by IP address
- Websites: a page that closes its own window no longer stops the page engine - the ADJD website's sign-out page does this some minutes after the site is opened. Before, every page after it stayed blank, and a hand over the Leap Motion sensor moved nothing on the page, until the software was started again
- Websites: the ADJD website signs a signed-in PC out by itself after six minutes without a touch and then shows its white page asking to close the browser. A screen no longer stands on that page: the page that was opened comes back by itself, on the kiosk and on the room displays
- Websites: if a page engine loses its window all the same, the software starts it again by itself and opens the page that was asked for
- The Report says whether a proxy is set in Windows on the PC, and each time a page asked to close its window
- Pillar Motion follows the motion controller's own command list. Release Brakes sends RSBRK: the motor power is released and the brakes open. Set Home sends Z and saves where the pillars stand as the home position, after a second tap. Return Home sends HOME. Before, Z and HOME were the other way round and the release command was RS
- Pillar Motion: on the S stop - three clockwise circles over the pillars - the pillars complete the turn they are in and then come to the stop
- The update page has a new loader: a glowing orb whose rim lights as the content arrives, with the live percentage at its heart and the status, the bar, the time and the file count under it. The logo no longer stands on this page
- A rare error while a text was being placed is caught, so the text stays as it was drawn

## v1.4.7 - 2026-12-22

- Leap Motion: the sensor keeps working through the day. When its frames stop, the sensor drops off or its reader stands still, the software connects to the sensor's service again by itself - what closing and opening the software did before
- Leap Motion: one frame the gesture set cannot take no longer stops the frames after it. The set starts clean and carries on
- Leap Motion, a record in the Report: every change is written with its time - the service connected or gone, the sensor attached or gone, frames stopped and back, this window in front or behind, something pushed on the screen or not, each new connection and why - and one line for each minute a hand was seen. Download Report gathers it in Leap_Health.txt for each PC
- Websites on the building's own network: an address typed without http:// that is a computer name or an IP address now opens as an http:// site, on the kiosk and in the console. A computer name typed with its port or a path opens the site instead of a search
- Websites on the building's own network: when such a site does not connect on https:// it is tried once on http://, and the other way round. Sites on the internet are never changed
- The Report says more when a page does not open: the reason, the state of the page channel, and when the PC's network proxy asks for a name and password

## v1.4.6 - 2026-12-22

- Leap Motion, scrolling: move the whole open hand up or down, the same way it moves left or right for next and previous. One stroke is one step, and the content follows the hand: hand up goes further down, hand down goes back up
- Leap Motion, what the up and down stroke does: on a website it scrolls the page; on a PDF or document it goes to the next or previous page; on a zoomed picture or page it moves the view. On a picture at its full size and on a film it does nothing
- Leap Motion, closed fist: a fist held still pauses a film and opening the hand plays it again. The fist no longer scrolls or turns pages. A fist moved up goes Home, a fist moved down shows All Pages
- Leap Motion, selecting: while the finger pushes forward a ring fills around the cursor, and a tick shows when the click is taken - the same kind of mark the zoom shows
- The PCs now find each other by computer name instead of by IP address. The four computer names of the site are set by default. On a PC updated from an earlier version the list takes the names by itself, and the address it used before is kept as a reserve
- Settings > IP ADDRESSES: each PC's box takes a computer name or an IP address. The page has letter keys, and beside each box it shows the address the name has now, or Name Not Found
- Settings > IP ADDRESSES, new switch IP ADDRESSES ON / OFF. On (the default): a box may hold a name or an address, and when a name is not found the address used before is tried. Off: computer names only. The kiosk sends the list and the switch to every PC
- The pillars' motion controller keeps its IP address

## v1.4.5 - 2026-12-17

- Stay awake: while the software runs, the PC does not go to sleep, turn its screen off or lock by itself. It is on by default on every PC. When the software is closed, Windows follows its own settings again. A lock that the site's IT forces by policy still applies
- Leap Motion, Expert gestures: the sensor now follows the whole hand - thumb, fingers and palm - not the index finger alone
- Leap Motion: the cursor stays on the screen while the thumb and index finger are pinched, and moves with the hand
- Leap Motion, zoom in: pinch, hold for half a second (the cursor shows +), then move the thumb and index finger apart. Zoom out: hold the hand open for half a second (the cursor shows -), then bring the thumb and index finger together
- Leap Motion, zoom: the part under the cursor stays under the cursor and the rest grows around it, as with a mouse wheel on a PDF. It works the same on pictures, PDF pages, films and websites, from 1x to 4x, and it moves smoothly with the fingers
- Leap Motion, next and previous: move the whole open hand from right to left for next, from left to right for previous. Drawing circles with a finger no longer changes the picture
- Leap Motion, clicks: opening or closing the fingers is no longer taken as a click

## v1.4.4 - 2026-12-16

- Leap Motion sensor: Expert mode is now on by default on the room displays, with the sensor on the desk in front of the presenter. A display that was set to another placement is set to Desk once, and its cursor calibration starts again
- Leap Motion, Expert gestures: point = the cursor; a short push forward = a click (on a film: play or pause); an open hand swiped left or right = next or previous (on a film: 10 seconds back or forward; on a web page: back or forward); a closed fist moved up or down = the next or previous PDF page, or scrolls a web page; a closed fist held still = pause, the hand opened again = play; a pinch = zoom; a swipe up = home, a swipe down = all pages
- Leap Motion, calibration: point at each target and hold the finger still for a second - a ring fills and the point is taken. A push is no longer needed
- Leap Motion, clicks: a gentle push is enough (a fast push was needed before), also when the thumb moves a little
- Leap Motion, fewer wrong page turns: pointing or moving the cursor no longer turns a page, a jump in the sensor's tracking is ignored, and two swipes need a short pause between them
- Leap Motion: a hand held too low over the sensor shows Raise Your Hand Higher, and a sensor turned the other way round is found by itself
- Websites that ask for a user name and password (such as Live Apps) now ask in the software's own Sign In panel, typed with the kiosk keyboard - no window opens outside the software. Remember On This Kiosk keeps the sign-in for that site, so it opens by itself next time; Settings > WEBPAGES > FORGET WEBSITE SIGN-INS clears them. A room display showing the page gets the sign-in from the kiosk
- Websites: a page's own messages (alerts, questions, a box to type in) show as the software's box, and the page gets the answer - before, the page engine answered every question Cancel by itself and the message never showed. Choosing files, printing and links to other programs (mail, phone) stay inside the software, with a short note on the screen
- The Windows taskbar stays hidden while the software runs full screen, and any window of the web engine outside the software is closed at once
- Kiosk keyboard on websites: it opens on any tap on a text field - also on a zoomed-in page and on a field inside a part of the page from another site - and never covers the field tapped: it opens below it, or above it when there is no room below
- Kiosk keyboard: drag its top bar to move it, and drag its lower right corner to make it smaller or larger (60 to 100 percent, kept for next time). The top bar shows what the field holds, a password as dots
- Settings > REPORT > DOWNLOAD REPORT now also includes the Leap sensor's last hand recordings (Diagnostics > Record), so the gestures can be tuned from the site

## v1.4.3 - 2026-12-15

- Kinetic Pillar Control, two stops: three clockwise circles over the pillars now send a rotation stop (S) - the pillars stop turning, with a gold pulse on the screen. Three anticlockwise circles send the emergency stop (ESTOP), with the red pulse as before. Each says on the screen whether the pillars took it. Settings > Pillar Motion lists both
- Web page links on the pillars: a link added in the Content Console (Kinetic Pillars > Pillar Links) that is not a picture or a film file is a web page. It is now shown live on the pillar it is put on, across its whole screen; before, it was taken for a film and the pillar stayed black. Picture and film links work as before
- Kinetic Pillar Control on the kiosk: a web page link's tile, and the pillar of the preview it is put on, show a picture of the page, taken again about every 10 seconds while the page is shown. Until the picture comes, or if the page cannot be opened from the kiosk, they show the web page mark and the link's name
- Content Console, Kinetic Pillars: the scenes are motion only - Scene 1 sends A, Scene 2 sends B, Scene 3 sends C, and the pillar screens keep what they show. Pictures, films and web pages are set only under Pillar Links; on the kiosk they are under URL, to put on any pillar
- A pillar link changed in the Content Console (a new address for the same link) now changes on every pillar showing it, within about 5 seconds; before, the pillar kept the old address
- Content Console, Pillar Links: each link shows the date it was added and its last update; its name, address and place in the list can be changed. A web page link is marked Web page (it was marked Check link) and saves without a warning

## v1.4.2 - 2026-12-15

- Watchdog on every PC: the watchdog is now on as delivered on the Kinetic PC too, as on the kiosk, the Server PC and the Discussion PC. A PC where it was switched off by hand keeps its setting
- Start after a restart: with the watchdog on, the software adds itself to Windows start-up from the folder it runs from, so it starts again when the PC is restarted, and updates keep it right. Older start-up shortcuts of the software from other folders are removed, so only one copy starts. One that Windows only lets an administrator remove is named on the Watchdog page, to be removed by hand
- Settings > Watchdog: each PC's row now also says whether the software starts with Windows after a restart, and the Kinetic PC has its own row. On a display PC the page also says whether Windows signs in by itself after a restart. Windows auto sign-in is a Windows setting made on each PC
- Kinetic Pillar Control: a new URL choice in the content drop-down lists the picture and film links added in the Content Console (Kinetic Pillars > Pillar Links, as many as needed). Put one on any pillar or across all four, like a picture or film from the CMS; the pillars play it straight from its link. All Media lists them too

## v1.4.1 - 2026-12-15

- Kinetic Pillars: Scene 1, Scene 2 and Scene 3 now send their motion (A, B or C) to the pillars' motion controller, the address the site gave for it. The pictures and films still go to the Kinetic PC as before. A kiosk that held the Kinetic PC's address as the controller moves to the new one by itself
- Settings > Pillar Motion (new page on the kiosk): Release Stop (RS), Return Home (Z) and Set Home (HOME) for the pillars' motion, for use after an emergency stop. Set Home asks for a second tap before it is sent. The page also shows the controller's address and the last command sent or reply heard
- Kinetic Pillar Control: emergency stop. Drawing three clockwise circles with one finger over the pillars sends the stop (ESTOP) to the motion controller. The pillars pulse red and the line under them says the stop was sent; the pictures and films keep playing
- Content Console > Kinetic Pillars: each scene has its own link box again. Paste the picture or film link, press Save, and the scene plays it on the kiosk within about 5 seconds. The Saved Links list and its drop-down are removed

## v1.4.0 - 2026-12-14

- Kinetic Pillars: the pillars no longer switch on their own between the content sent and an earlier picture. The pillars now follow one kiosk only, the one last used, so content placed or a scene started stays on the pillars
- Kiosk: only one copy of the kiosk can run on a PC. Starting it a second time brings the kiosk that is already running to the front instead of opening another copy. Two copies running at once had made the pillars switch between two pictures every second
- Scene 1, Scene 2 and Scene 3 on Kinetic Pillar Control checked again: each sends its motion (A, B or C) and plays the picture or film set for it in the Content Console across all four pillars

## v1.3.9 - 2026-12-14

- Ticker LED: new Pause button on the kiosk's Ticker Control > Content page, beside Remove Content. Pause stops the picture or film from sliding and keeps it standing still in the centre of the Ticker LED; Play lets it slide again. A welcome or live message still plays over it, and then the still picture comes back
- Ticker LED: a live message sent with Add to Queue while the Ticker shows only the ADJD logo now plays at once. Until now it waited behind the logo and never appeared

## v1.3.8 - 2026-12-11

- Web pages on the Meeting Room and Discussion Room displays answer a finger at once: a tap on a button, a filter or a drop-down list clicks the moment the finger lifts, also after a longer or slightly moving press. The page's own menu (back, forward, reload) opens only when the finger is held still until the gold ring is full, about 3 seconds
- A hand or palm resting on the glass is no longer taken as a touch and no longer zooms or moves the page. A second finger that stays still while another one taps is left out
- Website Search on the kiosk: the on-screen keyboard opens only when a field on the page is tapped, so it no longer covers a page that has just opened
- Kinetic PC: new choice Four Outputs in Settings > Display. Each of the PC's four screen outputs shows one pillar. On a PC with four or more screens it is the setting as delivered. Identify shows each pillar's number on its own screen; tap two screens on the page to swap them, and the order is kept
- Kinetic pillars when nothing is playing: the ADJD logo stands across pillars 2 and 3, half on each, and pillars 1 and 4 are black
- Kinetic Pillar Control on the kiosk: the preview shows four separate tall frames in the real pillars' proportions
- The software's memory no longer grows while it runs. Until now each display took about 40 to 150 MB more every hour, even when idle

## v1.3.7 - 2026-12-11

- The site's addresses are built in: Server PC 10.100.49.231 (Meeting Room, Ticker and the content), Kiosk PC 10.100.49.238, Discussion Room PC 10.100.49.233 and the Kinetic PC 10.100.49.188, which also receives the pillars' motion commands. A PC that kept the earlier list (10.100.49.230 / .238 / .232) moves to the new addresses by itself; addresses typed on a PC by hand stay as they are
- The content console is now at http://10.100.49.231:8790/cms/
- New Settings > Watchdog on the kiosk and on every display: when the software closes by itself or its screen stops answering for 60 seconds, it is started again in about ten seconds. Closing it on purpose (Exit Application, Alt+F4, a software update) closes it for good
- The watchdog is on as delivered on the kiosk, the Server PC and the Discussion Room PC, and off on the Kinetic PC. The kiosk's Watchdog page switches it on or off for the kiosk, the Server PC and the Discussion Room PC; each display PC's own Watchdog page switches its own
- Settings > Report: every time the watchdog started the software again is written in the record (WATCHDOG)

## v1.3.6 - 2026-12-10

- The software no longer closes by itself when the content server does not answer. Until now, if the address of the content server gave no answer at all (for example, the kiosk's PC was on a different network from the Server PC), the kiosk closed by itself within about two minutes of every start. It now keeps running, shows the content it already has, and takes new content as soon as the server answers again
- The same protection is in the display software and in the software update check: a server that gives no answer can no longer close the software
- Settings > Report: a call to the content server that gets no answer is now written in plain words, with the time it waited (for example: no answer within 8 s)
- Settings > Report: the downloaded file held the kiosk's record twice, in a folder named kiosk and again in a folder named this-screen. Each record is now in the file once

## v1.3.5 - 2026-12-09

- A web page that stops answering no longer freezes the software. Until now, if the engine that draws a web page stopped answering, the kiosk or a display could stop with it until the software was closed and started again. Now the software goes on working, starts that engine again by itself after 12 seconds without a picture from it, and opens the same page again. No restart is needed
- Every screen now writes down what each website did on it: that it opened and in how many seconds, or that this PC could not open it and the reason. A web page is fetched by the PC that shows it, over that PC's own network connection, so a page that is fine on one screen and white on another is explained by that screen's own record
- If the software's own screen ever stands still for more than five seconds, that is written down with the time, what it was waiting for, and how long it lasted
- New page: Settings > Report. The kiosk and every display screen now keep a record of what they do on the network, with the date and time on each line: each PC coming on line or not answering (and for how long), how quickly each display answers the kiosk, everything sent to a display and received by it under the same number, every call to the content server that failed or was slow, each file fetched with its size and time, and any moment the screen stood still
- Download Report on that page saves the record of every screen of that PC as one file, ADJD_Report_(date)_(time)_(PC name).zip, in Documents > ADJD Report. Press it on each PC whose record is wanted; the page shows the name of the file saved. The record is kept for 7 days, one file a day, and is never sent anywhere
- The saved file holds the record and the software's plain logs only. No settings file is included, and keys, PINs and passcodes are taken out of every line

## v1.3.4 - 2026-12-08

- The Kinetic PC (the PC that drives the four pillar screens) is now one of the kiosk's fixed PCs, like the Server PC and the Discussion Room PC. Settings > IP Addresses has a KINETIC PC row, blank until its address is set on site; once it is saved, the kiosk sends the pillars' content, the scenes' content, the sync and Update Now straight to that address. While the row is blank the kiosk finds the pillar screens on the network as before, and the row shows the address a pillar screen answers from
- Settings > Software Update on the kiosk lists the Kinetic PC and its version under the Server PC and the Discussion Room PC. The time of the last check now stands on the Latest line

## v1.3.3 - 2026-12-08

- Websites on the kiosk and on the Meeting Room and Discussion Room displays: a finger now works a site's own lists the way it does in a browser - a drop-down filter, a date, a time or a colour opens as the site shows it, a finger scrolls the list and a tap picks the item, and the page's filters update as they do in Chrome
- A value picked from such a list on the kiosk is set on the display showing the same page, and the other way round; the list itself opens only on the screen being touched

## v1.3.2 - 2026-12-08

- Kinetic Pillar Control: Scene 1, Scene 2 and Scene 3 now drive the pillars' motions. A tap sends the motion command (Scene 1 = A, Scene 2 = B, Scene 3 = C) to the pillars' motion controller and, at the same moment, shows that scene's picture or film across all four pillar screens, rising from black; a second tap sends the command again and starts the content from the top
- A scene ends, and the pillars go back to what was placed on them, when Full Screen, 4 × 1, 2 × 1 or Reset is pressed or content is placed on a pillar. A dot on a scene button means content is set for it. The Save button and the saved scenes are removed; Reset takes the whole row
- Content Console: a new Kinetic Pillars section. Picture and film links (JPG, PNG or MP4) are kept as Saved Links, as many as needed (add, rename, reorder, remove), and each scene picks one from a list, or nothing (the scene then sends its motion only); previews are divided at the four pillars' seams. The kiosk picks up a change within about five seconds and keeps the last links it received
- Settings > IP Addresses: a KINETIC PILLARS row for the motion controller's address (blank until it is assigned) and a MOTION LINK row: command port 8008, reply port 4245, UDP or TCP, the letter alone or the letter and Enter. Whatever the controller sends back is shown beside its address

## v1.3.1 - 2026-11-30

- On the Meeting Room and Discussion Room displays, a finger on a text field of a website (a user name, a password, a search box) now brings up the Windows touch keyboard, and it goes away when the field is left; what is typed on it goes into the field

## v1.3.0 - 2026-11-27

- Websites on the kiosk are drawn at the kiosk screen's own resolution, pixel for pixel, so text is as sharp as in a browser on the same screen
- On the Meeting Room and Discussion Room displays, whatever is typed on the display itself (the Windows touch keyboard or a keyboard plugged into its PC) now goes into the website's field: user names, passwords, Tab, Enter, Backspace, the arrows, copy and paste
- A saved bookmark that is opened keeps its address when the address bar is tapped, so a few letters can be changed and a second address opened; a site that cannot be reached keeps its address too
- When the kiosk wakes from its rest (the black screen or the screensaver), a 2-second start-up film plays on the kiosk and on every display (Meeting LED, Discussion display, ticker and pillars), each at its own resolution, ending on the ADJD logo before the home returns
- A touch test page comes with the software for checking touch, multi-touch, double tap, long press, scrolling, pinch zoom, drag, drag-and-drop, a 3D model, tabs and a sign-in form without the internet: http://<content server>:8790/test/ (on site http://10.100.49.230:8790/test/)

## v1.2.9 - 2026-11-27

- Web pages on the kiosk and on the Meeting Room and Discussion Room displays now work with touch as on a tablet: several fingers at once, double tap (opens what a double-click opens), smooth scrolling up, down and sideways with a glide, and pinch to zoom
- Hold a finger on a web page to open its options: the site's own menu, or Back, Forward and Reload (and Open Link, Copy Link, Copy or Paste where they apply)
- Drag-and-drop on a website works by touch: hold an item, move it onto the drop area and lift
- The website on the kiosk now fills the width of the screen and is laid out for the kiosk itself, so it is sharp and readable; each room display lays the page out for its own screen
- A tap on the kiosk reaches the same button, field or link on the room's display, and the room follows the kiosk's scrolling
- Tapping the address bar of an open page keeps its address, with the cursor where you tapped, so it can be edited; Clear still empties it

## v1.2.8 - 2026-11-20

- A room's wall never shows an earlier page while a new one is loading: it shows "Opening" with the page's name until the page arrives
- The pictures section comes back by itself when Website, Pillars or Ticker is closed
- Rooms on the bar is now Position: Position 1 = Meeting Room, Position 2 = Discussion Room; choosing one closes the menu, and swipe up and swipe right follow it
- Scale is a small panel inside Position (Full Screen, Scale to Fit, Actual Size, Left / Centre / Right, zoom) for the room in front; the room preview pop-up no longer opens on the kiosk; Back closes an open bar menu
- Website page: two guide lines show how a bookmark is sent to each room and what the two screens are for (Dynamic Grid: up to six pages)
- Website keyboard: its own close key, the marks (#+=), Caps (Shift twice), ! ? and the comma; the cursor moves by its two keys or by a touch in the address, so a mistake is corrected where it is

## v1.2.7 - 2026-11-18

- The three PCs work on fixed addresses: Server PC 10.100.49.230 (Meeting Room, Ticker and the content), Kiosk PC 10.100.49.238, Discussion Room PC 10.100.49.232. Every screen reads its content from the Server PC only - nothing searches the network or follows another server
- The kiosk is the master: when the address list is changed on the kiosk it is sent to every PC, and each PC keeps it
- The display software on the Server PC serves the content by itself; on any other PC it does not
- Every push, the ticker and Sync go straight to the listed PCs as well as to the whole network
- Update Now on the kiosk also updates every display PC (each PC needs internet at that moment), and the Software Update page on the kiosk shows the version of each PC. On a PC with two displays both close and start again together
- Sync says what is wrong: the content server is not answering, or the content server is empty

## v1.2.6 - 2026-11-17

- The licence check is removed: every part of the software runs without a licence file, nothing expires and no machine is measured
- The Licence page is no longer in Settings, and the bar carries no locks

## v1.2.5 - 2026-11-16

- Websites on a room display are the exact replica of the kiosk's page, both ways: what is tapped, scrolled or typed on the kiosk happens on the display, and a touch on the display's glass - or the hand over the Leap sensor - happens on the kiosk's page too (Same as Kiosk is removed)
- The dynamic grid takes up to six websites (three columns in two rows) and works as a KVM: tap a page of the grid - on the kiosk or on the display itself - and that is the page you control
- The Website page is laid out like SyncStream 2.0's dashboard: the two rooms' screens side by side with every page standing on them, Clear Walls beside them, Single Page and Dynamic Grid under them, and the presets as a row of cards along the bottom. Tap a preset and its page card is laid on the table; swipe a card up or to the right to send it, pull it down and it goes off. The address bar, the keyboard, Go and Bookmark are as they were
- On the Website page: Position 1 and Position 2 choose the room the kiosk stands in (1 = the Meeting Room, 2 = the Discussion Room, the same choice as the Rooms menu) - the two rooms' screens change places, up is the room the kiosk stands in and right is the other; Swap makes two pages of a room's grid change places - tap Swap, then the two pages
- The bookmarks row slides: with more than five saved websites a sideways swipe on the row shows the next five (the arrow keys stay); the Bookmark button is smaller
- Front and right: a swipe up sends to the room the kiosk stands in, a swipe to the right sends the same content to the other room (the left stays closed)
- Leap Motion on the room displays: the Expert gestures with the sensor on top of the screen are the default; a pinch zooms into the spot under the cursor; scroll, click and zoom steer the website
- Sync from the kiosk reaches every display by two paths, three times - the Discussion Room display syncs with the others
- Admin > Display > Font: eleven typefaces to choose from, Times New Roman among them, applied at once; the room displays follow the kiosk's choice
- The blurred side cards no longer flicker
- Pure black, never grey: the panels, keys and chips stand on black with the gold line; the chosen bar button is clear glass with a lit edge; the cards are a little glassier

## v1.2.4 - 2026-11-12

- Plain black behind every screen of the kiosk and the displays (ADJD Black): no picture and no pattern, the transparent glass itself
- The kiosk's home page shows the department's building with the official logo beside it; every display's idle screen shows the logo alone, centred, in its white plate
- Every display draws at its own resolution, whatever its size or shape: the logo keeps its true proportions everywhere - on a narrow pillar it is the same logo plate, smaller - and nothing is stretched
- A new task bar across the whole width, its corners marked: Website, Displays and Rooms on the left, Home and Back in the middle, the language at the right; the icons alone, the chosen one in its box with its name; on a page, Pictures, Films and Documents above the bar under the media
- Displays opens Ticker and Pillars, Rooms opens Meeting and Discussion: the chosen room is marked in red, with a green dot while its display is connected
- The cards run edge to edge with the cards coming in from the sides blurred, a smooth spring when they move, and arrows and dots under the row
- The cards in the SyncStream look in black and gold, smaller: the card in hand glows in gold on clear, blurred glass; lights travel along the screen frame
- A frosted-glass finish made for the transparent display: the cards, the panels, the bar's chosen button and the menus are lit like glass, brighter at the top with a light edge
- The cards stand apart as in SyncStream 2.0, the sides smaller and softer as they fall back; the card in hand comes out of the display: its picture stands off its glass and shifts as it sways, it floats gently, and a light slides across its glass
- The card in hand glows along its border line only - no glow round it or under it
- The cards are clean: only their border line, the picture and the name - the lines, barcode and marks inside them are gone, and the name keeps its place on the card as it moves
- Pictures, films, documents and websites sent to a display are sharper
- Websites on the room displays can share the screen: a second, third and fourth page sent to the Meeting or Discussion Room splits its screen into a grid (Single Page in the room preview keeps one page)
- The website on the kiosk mirrors the room screen exactly: the full desktop page laid out as the selected display shows it, at that display's shape - the same layout and the same part of the page, a tap or a scroll landing on the same place
- ADJD Black is the default on every display

## v1.2.3 - 2026-10-30

- The official ADJD logo with the crest in its gold frame, on every screen and in the content console: the kiosk's home page, the displays' home screen, the ticker and the pillars when nothing is sent, and the sync page

## v1.2.2 - 2026-10-30

- The ADJD logo with the crest in its gold frame, everywhere: the kiosk, the displays and the content console
- The kiosk opens on ADJD Black by default (Admin > Theme still offers the other backgrounds)
- Admin > Media Library > Clear Cache: deletes the downloaded content files and old update files, then reloads the content from the content server (the settings are kept)
- A website sent to a room fits that room's display: Match Display (the default) or Same as Kiosk, under the website in the room preview
- The page control of a document sent to a room closes when another option is chosen
- Every web engine has a folder of its own: no stray Chromium window, and the website always loads on the display
- The displays move to their own screens by themselves when a screen is switched on or plugged in after the PC started

## v1.2.0 - 2026-10-19

- Themes: the Government of Abu Dhabi brand guidelines four backgrounds in Admin > THEME - ADJD White (cream with maroon and gold, the default on the kiosk and every display), ADJD Black (the lockup in its white holding shape), ADJD Grey and ADJD Green
- The look: the HUD kit, the screen frame open at the corner mark, the section cards as a picture carousel (the card in hand lit, its neighbours turned and blurred), every task-bar icon with its name under it so the Discussion Room and the Meeting Room read as words, the chosen room on a maroon tile; the frame band shows only with the task bar
- Full Screen on the room preview fills the whole display edge to edge (no logo side, no squeeze); Left / Centre / Right stand aside while it is on
- Website Search to a room: the room display starts loading a page the moment it is opened on the kiosk, so the push shows it at once; a finger dragging the kiosk page scrolls the room page with it (every step of the drag arrives)
- Feedback stays in the visit record and the Excel export - it is no longer shown on the ticker
- The room preview shows the display address on its own line under the room name
- The room switch on the task bar lights the room it runs in; the kiosk finds every display by itself; Ticker Control Welcome page (name, company, special welcome, description for the record); the demo PC runs the Discussion display and the Ticker from one copy, each at its real display shape

