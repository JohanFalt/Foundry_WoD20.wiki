# Troubleshooting - World Size

Foundry stores each world as a database. A large world loads slowly and can exceed storage limits, for example on The Forge.

## What takes up space

- **Chat messages.** Every roll is a chat message. Each die icon is embedded in the message, so a long campaign can grow quickly.
- **Actors and their items.** An actor's abilities, powers and other items are stored with the actor.
- **Compendiums.** They are not loaded with the world, but they are still stored in the world's folder and count toward storage.

## Reducing the size

1. Export the chat log, then clear the chat.
2. Move inactive actors and items into compendiums.
   - A world compendium reduces the number of active documents, which speeds up loading. It still counts toward storage.
   - A Shared Compendium module, created with The Forge's tool, also removes the content from the world's storage.
3. Close the world cleanly so the database is compacted.
   - Locally: click **Return to Setup**.
   - On The Forge: shut down the server from **My Foundry**.
   - Closing the browser tab without doing this can skip compaction. Deleted data then stays on disk, and in rare cases the database can be damaged.
4. Check the size again.

## Checking the size

- **The Forge:** on the My Foundry page, click **View Data Storage**.
- **Locally:** check the size of the world's `data` folder.

## Further reading (The Forge forums)

- [World Size Check](https://forums.forge-vtt.com/t/world-size-check/12105)
- [Why does my game data increase, for no apparent reason?](https://forums.forge-vtt.com/t/why-does-my-game-data-increase-for-no-apparent-reason/15399)
- [Large World warning](https://forums.forge-vtt.com/t/large-world-warning/129713)
- [Shared Compendiums](https://forums.forge-vtt.com/t/shared-compendiums/15473)