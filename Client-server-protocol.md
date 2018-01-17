This page should serve as a quick introduction on how the client-server Cockatrice protocol is implemented, how to expand it and keep backward compatibility as much as possible with old versions of the software.

## The problem
When a few Cockatrice uses want to play together, they usually connect to a Servatrice server.
The main server tasks are:
1. to handle client connections (tcp / websocket);
2. keep a list of rooms, games and their players;
3. receive messages and actions from users and validate them;
4. inform each player about other players' actions;
5. persist some of this data to a database.

The main focus of this page is how points 3 and 4 are implemented, and how to bootstrap a raw tcp connection to a successful login.

# Basics
Cockatrice and Servatrice (the Cockatrice server) need to exchange informations between them. They both keep these informations stored in [objects](https://en.wikipedia.org/wiki/Object_(computer_science)), so they need a way to transform these objects to a format that's suitable to be transferred using a network connection. This process is commonly called [serialization](https://en.wikipedia.org/wiki/Serialization).

Cockatrice uses Google's [protobuf](https://github.com/google/protobuf) library to handle communications between the server and the client. Protobuf consists of:
* a pseudo language used to define data structures (usually in ".pb" files)
* a "compiler" that translates pb files to a representation usable in your favorite programming language (es. to a c++ class);

Cockatrice's protobuf definition files lives in the [common/pb](https://github.com/Cockatrice/Cockatrice/tree/master/common/pb) directory. Each file contains one or more message definition, its variables, constraints and any related information.
Before Cockatrice and Servatrice are built, each message defined in pb files generate a corresponding c++ class; both Cockatrice and Servatrice includes those common files, in order to share a common base of messages that can be used to exchange data between them.

# ## Message types
Cockatrice messages can be grouped in:
* Commands: when the player makes an action, Cockatrice creates a "Command" message and sends it to the server;
* Responses: when the server receives a player command, usually replies with an outcome or the requested informations;
* Events: when the server accepts a player's command, it usually also informs other players about what happened;

## Commands

A [CommandContainer](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/commands.proto) is the basic structure used by Cockatrice to send one or more commands to the server:
```
# defines that Cockatrice is using version 2 fo the protobuf data exchange format
syntax = "proto2";

# imports subgroups of available commands
import "session_commands.proto";
import "game_commands.proto";
import "room_commands.proto";
import "moderator_commands.proto";
import "admin_commands.proto";

# CommandContainer is the base message used to send one or more command to the server
message CommandContainer {

    # each message is identified by its unique command id: an incremental number
    optional uint64 cmd_id = 1;
    
    # a command can be contextualized to a specific chat room or game
    optional uint32 game_id = 10;
    optional uint32 room_id = 20;
    
    # the CommandContainer can contain one or more command of every defined type
    repeated SessionCommand session_command = 100;
    repeated GameCommand game_command = 101;
    repeated RoomCommand room_command = 102;
    repeated ModeratorCommand moderator_command = 103;
    repeated AdminCommand admin_command = 104;
}
```

As visible from the file, commands are grouped in:
* [Session commands](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/session_commands.proto):  basic connection handling (eg. Command_Ping, Command_Login), user profile management (Command_ForgotPasswordRequest, Command_AccountEdit), list users, room and games, replay and deck transfers;
* [Game commands](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/game_commands.proto): game actions like shuffling (Command_Shuffle), card movements (Command_MoveCard, Command_DrawCards), players (Command_Kick, Command_Concede), arrows, counters, etc..
* [Room commands](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/room_commands.proto): actions that can be done inside a chat room: say something (Command_RoomSay), game creation (Command_CreateGame, Command_JoinGame)
* [Moderator commands](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/moderator_commands.proto) and [Admin commands](https://github.com/Cockatrice/Cockatrice/blob/master/common/pb/admin_commands.proto): special actions that can be done by a moderator or admin user, like ban an user (Command_BanFromServer) or shutdown the server (Command_ShutdownServer).

