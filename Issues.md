## A potential desync issue that arises from chatroom history only being stored among the members of the chatroom

Suppose there is a chatroom with four users, Alice, Bob, Carol, and Dave (in accordance with tradition)

Suppose after all four chat for a while, Carol and Dave go offline for a bit (network issue, away from wifi, whatever)

Alice and Bob chat further, potentially adding more blocks to the chat.

Alice and Bob go offline. Later, Carol and Dave come back online, and start chatting further, adding more blocks, continuing the conversation that was left off when all four were together.

Now the chat history is desynced between Carol and Dave's version, and Alice and Bob's version.

(Note: Could also happen via a network split or such, so that everyone's online at the same time, just partially isolated from each other networkly speaking)

We need to come up with a merge protocol. (And possibly allow chat data to be stored in the DHT as well)