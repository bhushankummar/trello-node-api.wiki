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

### Members

#### Search Member
```js
    Trello.member.search('MEMBER_ID').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Search Field Member
```js
    Trello.member.searchField('MEMBER_ID', 'FIELD_NAME').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Search Member Board
```js
    Trello.member.searchBoards('MEMBER_ID').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

