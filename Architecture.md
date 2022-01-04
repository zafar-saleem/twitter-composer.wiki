I chose an Event based architecture for this project as it is a small scale project. The whole architecture can be viewed on this [link](https://app.terrastruct.com/diagrams/1700407346#layer=15271970).

I developed an EventBus Layer which is based on PubSub design pattern. Therefore, when one component needs any data from another component, I dispatch an event and listen to that event in targeted component and I can also pass on data back and forth.

List of all events are mentioned in `config/events.js` file.