# Here we list everything you need to know about working with the Chatbot
The chatbot is provider by Melu.

## Adding the chatbot to a new State and their Counties and Cities
- Create a new block call {State} Chat.
- Recommended to copy and paste from another functioning State Chat block
  - Few things first...
    - Full HTML filter
    - click on Source
    - paste in the code
    - change the id 
- Add this to the secondary area
 - Current all the blocks are kept in alphabetical order

## Adding the chatbot button to the main content area for mobile
- You will need to edit the Panels for State, County and City variants (yes all 3, so 3 times you do below)
  - Click the gear for Chat Button Mobile (top right)
  - Click visibilty rules
  - Add `us/{State}` and `us/{State}/*`
  - Updated and State
- FYI there is already css to control this only to show on mobile (currently anything less than 769px).

## Development Notes
- Melu wants you to add their javascript and php file on page load, as they have their own script on their server that on the browsers `load` javascript event.
- This was causing the site to load slowly (even-though the script had `defer` which should only fire after page has completely loaded)
- Workaround is a custom javascript {theme}/js/melu.js that 
  - grabs their script, which the correct id passed to it
  - trigger a new `load` event
    - FYI triggering a new `load` event is not recommended, as other things could be trigger on this, however currently there is no side effect.  This could change with additional code/features added.