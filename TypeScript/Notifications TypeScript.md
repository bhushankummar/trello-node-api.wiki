## Usage

```bash
export TRELLO_API_KEY=KEY
export TRELLO_OAUTH_TOKEN=TOKEN
```

## Configuration

Set your Trello Api Key and Trello Auth Token.

```ts
import * as TrelloNodeAPI from 'trello-node-api';
const Trello = new TrelloNodeAPI();
Trello.setApiKey(apiKey);
Trello.setOauthToken(oauthToken);
```

### Notifications

#### Search Notification
```ts
    try {
        response = await Trello.notification.search('NOTIFICATION_ID');
    } catch (error) {
        if (error) {
            console.log('error ', error);
        }
    }
    console.log('response', response);
```

#### Search Field Notification
```ts
    let response;
    try {
        response = await Trello.notification.searchField('NOTIFICATION_ID', 'FIELD_NAME');
    } catch (error) {
        if (error) {
            console.log('error ', error);
        }
    }
    console.log('response', response);
```

#### Update Notification
```ts
    let id = 'NOTIFICATION_ID'; // REQUIRED
    let data = {
        unread: false
    };
    let response;
    try {
        response = await Trello.notification.update(id, data);
    } catch (error) {
        if (error) {
            console.log('error ', error);
        }
    }
    console.log('response', response);
```
