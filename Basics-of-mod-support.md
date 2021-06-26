
## Introduction

This API is still in it's first version but we understand the importance of keeping it as stable as possible to avoid breaking the compatibility with other mods, for this reason we are commited to not adding any breaking changes anytime soon.

## Basic works of CSM

CSM enabled mods will have to implement two specific things, receiving changes from other players and sending local changes to other players, these are called CommandHandlers and Commands respectively.
Commands represent the network package, it's what transports the data that we need to send/receive.
Each Command then needs a CommandHandler which CSM.API will call automatically if a Command is received and the mod needs to implement in it the necessary logic to replicate this change in the clients side.
More details on this will come in the next sections.

## Download and import CSM.API

First, start by downloading the [latest stable version of CSM.API](https://github.com/CitiesSkylinesMultiplayer/CSM/releases/latest)
Add CSM.API.dll as a Dependency in your project.

## Implementing CSM support

The first piece of the puzzle that we need to implement is a Command.
Commands need to extend CSM.API.Command class and all properties should be covered by ProtoContracts.
Here is an example:
```
using CSM.API.Commands;
using ProtoBuf;

namespace SampleExternalMod.Commands
{
    [ProtoContract]
    public class TestCommand : CommandBase
    {
        [ProtoMember(1)] 
        public string testingData { get; set; }

        [ProtoMember(2)] 
        public string anotherTestingData { get; set; }
    }
}

```

The next logical step would be, we need to send this through the network when something happens.
To be able to send Commands we first need a Connection class, name it whatever you want but it needs to extend CMS.API.Command class.
Here is an example:
```
using CSM.API;

namespace SampleExternalMod
{
    class CSMConnection : Connection
    {
        public CSMConnection()
        {
            name = "Sample External Mod";
        }
    }
}
```

This class is the one that will allow you to send Commands to the other clients. Here is an example how this would be done:
```
public void SomeSpecialFeature()
{
      CSMConnection.Instance.SentToAll(new TestCommand()
      {
            testingData = "Hello",
            anotherTestingData = "This is a test"
      });
}
```

The final piece of the puzzle is the CommandHandler, it's what makes the other players actions appear on our client side.
CommandHandlers are called automatically by the CSM mod when a package comes in as long as you extend CMS.API.CommandHandler class.
So finally, here is an example:
```
using CSM.API.Commands;
using NLog;

namespace SampleExternalMod.Commands
{
    public class TestHandler : CommandHandler<TestCommand>
    {
        private static readonly Logger _logger = LogManager.GetLogger("CSM");

        protected override void Handle(TestCommand command)
        {
            _logger.Info(command.testing);
        }
    }
}

```

This is all, this is all you need to send and receive Commands using CSM mod.

## IgnoreHelper... what is it and why do we need it

Due to how Cities: Skylines works and the all mechanics needed to sync multiple clients, we end-up having to place listeners on player actions to trigger network packets which when we receive them in the other side and apply them re-trigger again the same listener which would trigger again the network packet to be sent back, resulting in infinit loops...
This is clearly an issue and this is why there's the IgnoreHelper.

To use it, just call `IgnoreHelper.Instance.StartIgnore()`, `IgnoreHelper.Instance.StopIgnore()` and `IgnoreHelper.Instance.IsIgnored()`.
I don't expect you to understand fully the IgnoreHelper by now, but to avoid duplication in the docs here is a [more detailed view over IgnoreHelper](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Tracking-changes#the-ignorehelper).
