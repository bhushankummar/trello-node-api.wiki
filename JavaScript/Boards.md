## Usage

```bash
export TRELLO_API_KEY=KEY
export TRELLO_OAUTH_TOKEN=TOKEN
```

## Configuration

Set your Trello Api Key and Trello Auth Token.

```js
var Trello = require('trello-node-api')(TRELLO_API_KEY, TRELLO_OAUTH_TOKEN);
```

### Boards

#### Create Board
```js
    var data = {
            name: 'BOARD',
            defaultLabels: false,
            defaultLists: false,
            desc: 'Board description.',
            idOrganization: 'BOARD123456789',
            idBoardSource: 'BOARD123456789',
            keepFromSource: 'none',
            powerUps: 'all',
            prefs_permissionLevel: 'private',
            prefs_voting: 'disabled',
            prefs_comments: 'members',
            prefs_invitations: 'members',
            prefs_selfJoin: true,
            prefs_cardCovers: true,
            prefs_background: 'blue',
            prefs_cardAging: 'regular'
    };
    Trello.board.create(data).then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Search Board
```js
    Trello.board.search('BOARD_ID').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Search Field Board
```js
     Trello.board.searchField('BOARD_ID', 'FIELD_NAME').then(function (response) {
             console.log('response ', response);
     }).catch(function (error) {
         console.log('error', error);
     });
```

#### Search Board Cards
```js
     Trello.board.searchCards('BOARD_ID').then(function (response) {
             console.log('response ', response);
     }).catch(function (error) {
         console.log('error', error);
     });
```

#### Update Board
```js
     var id = 'BOARD_ID';
     var data = {
         name: 'BOARD',
         desc: 'Board descriptions',
         closed: false,
         subscribed: false,
         idOrganization: '',
         prefs_permissionLevel: 'private',
         prefs_selfJoin: true,
         prefs_cardCovers: true,
         prefs_invitations: 'members',
         prefs_voting: 'disabled',
         prefs_comments: 'members',
         prefs_background: 'blue',
         prefs_cardAging: 'regular',
         prefs_calendarFeedEnabled: false,
         labelNames_green: 'Test Label 1',
         labelNames_yellow: 'Test Label 2',
         labelNames_orange: 'Test Label 3',
         labelNames_red: 'Test Label 4',
         labelNames_purple: 'Test Label 5',
         labelNames_blue: 'Test Label 6'
     };     
     Trello.board.update(id, data).then(function (response) {
         console.log('response ', response);
     }).catch(function (error) {
         console.log('error', error);
     });
```

#### Delete Board
```js
    Trello.board.del('BOARD_ID').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```