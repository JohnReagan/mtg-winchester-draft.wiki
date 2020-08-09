# Problem Statement
We need to maintain game state between users on separate machines. To do this, must meet these requirements:
* Game is uniquely identified
* Users are uniquely identified and tied to a game
* Game tracks which user is active (making a pick)
* Game provides current card pool to users
* State must be updated as other user takes action
    * Latency isn't a concern, since this is turn based (not real time)

# Proposal
I propose maintaining game state via sql tables and unique identifiers for games and users. Users will interact with game state via REST api. Client side polling can keep state in sync between users. First, will define endpoints, then underlying data model. 

## REST API
### POST /game/create
Create a new game
#### Parameters
* set - MTG set code (eg DOM)
* userToken - guid representing user creating game (generated client side, stored locally as cookie or local storage)
* userName - string for creating user
#### Return
* gameId - used to create url for sharing to add user

### GET /game/:gameId/user
Get users in specified game
#### Return
[{ userId: guid, userName: string}]

### POST /game/:gameId/user/add
Add user to a game. Game must not be started and below max players
#### Parameters
* userId - user to add to existing game
* userName - name for user in UI
#### Return
* none

### POST /game/:gameId/start
Start a game. Must have all users registered
#### Parameters
* none
#### Return
* none

### GET game/:gameId/piles
Get draft piles for active game
#### Return
[{ pileId: number, cardIds: number[]}]

### POST game/:gameId/user/:userId/pile
Draft pile for user. This clears the pile and adds to user card pool. Must validate that user is active user.  
#### Parameters
* pileId - pi
#### Return
* none

### GET /game/:gameId/user/:userId/pool
Get user pool of cards in draft
#### Return
* cardIds: number[]

### GET /game/:gameId/user/active
Get current active user for game
#### Return
* userId: number

## Data Model
Using mtg as schema
### mtg.games
* gameId INT NOT NULL PRIMARY KEY
* isStarted BIT NOT NULL
* isComplete BIT NOT NULL
* activeUserId STRING NOT NULL

### mtg.gameUsers
* userId string NOT NULL
* gameId int NOT NULL FK mtg.games
* combined primary key on userId, gameId

### mtg.gamePools
* gameId INT NOT NULL FK mtg.games
* poolId INT NOT NULL FK mtg.cardPools
* userId string NOT NULL
* currentIndex INT NOT NULL -- location in pool in draft
* Games have one pool per user

### mtg.cardPools
* poolId INT NOT NULL PK

### mtg.cardPoolCards
* poolId INT NOT NULL FK mtg.gamePool
* cardId INT NOT NULL
* orderId INT NOT NULL -- randomize order of cards on game start and persist

### mtg.gamePiles
* gameId INT NOT NULL FK mtg.games
* poolId INT NOT NULL FK mtg.gamePools -- indicate which pool is feeding this pile
* pileId INT NOT NULL PK

### mtg.pileCards
* pileId INT NOT NULL PK mtg.gamePiles
* cardId INT NOT NULL
* orderId INT NOT NULL -- track order cards are added to pile

### mtg.userCardPools
* gameId INT NOT NULL FK mtg.games
* userId STRING NOT NULL
* poolId INT NOT NULL FK mtg.cardPools