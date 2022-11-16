Home page:

  -- I want a title, that indicates this is the home page
  -- I want a field, where users can choose the game grid size and also the game mode
  -- probably should insert a footer, that is on every page

Game page:

 Before game starts:
  --indicator for game mode
  --indicator for game grid size
  --button for changing the game mode
    --game grid --- if (gameMode === 'free roam')
    --button for starting the game --- if (gameMode !== 'free roam')
  --option to change grid size --- if (gameMode === 'free roam')
  --footer

 When game starts:
  --indicator for game mode
  --indicator for game grid size
  --button for quiting the game
  --game grid
  --option to change grid size --- if (gameMode === 'free roam')
  --footer

 When game over or When user has quit the game:
  --indicator for game mode
  --indicator for game grid size
  --game score --- //the game score will still be listed in the database even tho a user has quit the game
  --button for restarting the game
  --option to change grid size
  --option to change game mode
  --footer