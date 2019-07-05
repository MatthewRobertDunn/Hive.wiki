## Channel split creates parallel blockchains

Suppose there is a chatroom with four users, Alice, Bob, Carol, and Dave (in accordance with tradition)

Suppose after all four chat for a while, Carol and Dave go offline for a bit (network issue, away from wifi, whatever)

Alice and Bob chat further, potentially adding more blocks to the chat.

Alice and Bob go offline. Later, Carol and Dave come back online, and start chatting further, adding more blocks, continuing the conversation that was left off when all four were together.

Now the chat history is desynced between Carol and Dave's version, and Alice and Bob's version.

(Note: Could also happen via a network split or such, so that everyone's online at the same time, just partially isolated from each other networkly speaking)

We need to come up with a merge protocol. (And possibly allow chat data to be stored in the DHT as well)

### Drop parallel blockchain

Select blockchain with most messages or most senders, drop the other one

### Merge blockchains

Merge blockchains into one containing all messages from both

### Include both blockchains in channel history?

How would we present this to the users in a way that's not mind blowing?

### Comments
Big splits are probably rare

Channel history is nice-to-have and not critical. Lost history is probably better than corrupt history
