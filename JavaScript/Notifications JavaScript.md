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

### Notifications

#### Search Notification
```js
    Trello.notification.search('NOTIFICATION_ID').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Search Field Notification
```js
    Trello.notification.searchField('NOTIFICATION_ID', 'FIELD_NAME').then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```

#### Update Notification
```js
    var id = 'NOTIFICATION_ID'; // REQUIRED
    var data = {
        unread: false
    };
    Trello.notification.update(id, data).then(function (response) {
        console.log('response ', response);
    }).catch(function (error) {
        console.log('error', error);
    });
```