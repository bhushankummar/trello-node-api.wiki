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

### Enterprises

#### Search Enterprise
```ts
    let response;
    try {
        response = await Trello.enterprise.search('ENTERPRISE_ID');
    } catch (error) {
        if (error) {
            console.log('error ', error);
        }
    }
    console.log('response', response);
```
