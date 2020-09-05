If you feel like you want to help us shape holotrack better, then you came to the right place. This guide will walk you through to our dos and don'ts, what you need to run the project and a whole lot more.


## First things first!

Make sure your device is within our minimum requirements. If not, then you must be running a pretty old potato from a bygone era. You will also need [Git](https://git-scm.com). *(P.S. We recommend WSL2 instead of installing git in your host machine, but that's our objectively biased opinion.)* 

We also recommend you develop holotrack on Windows version 2004 at the least. 19H2 is tolerable, however, we will not condone interop for Windows LTSC, Windows 8 and below. 

You will also need [.NET 5.0](https://dotnet.microsoft.com) to develop holotrack. While .NET 5.0 is not released yet, it has reached maturity that we can use it on production - you will be able to taste the future of .NET in this project every once in a while. This version of .NET is only supported b Visual Studio 2019 Preview and VS Code so you will be getting those instead.


## Our Contribution Guidelines

While we allow every kind of contributions, we still want to enforce quality and to prevent unnecessary dependencies in our project. Remember the paradigm "Less is More" for this project, because we're going to be using that a lot.

### Use the Standard Library/Built-in Project NuGet modules as much as possible!

While you might want to do something that requires a dependency, try to analyze and think if you can do it with only our provided NuGet modules, or the standard library. The .NET standard library contains almost everything you need to make a feature in holotrack, along with our own set of dependencies such as osu! Framework and osuTK (osu!'s specific fork of OpenTK). 

The more you can do a project without adding dependencies, the better; so as much as possible, use only the standard library or our NuGet dependencies. 

We will only allow dependencies if it's really that required, but we won't add things that .NET 5.0 already supports such as JSON parsing. We don't have beef with `Newtonsoft.Json`, it's just `System.Text.Json` exists already. No need for  a third party library for that!

### Minimum target version should be .NET Core 3.1 LTS

As of this writing, the current LTS is .NET Core 3.1 LTS, which .NET 5.0 is derived at. We require at least you support 3.1 LTS, but we're already migrating to .NET 5.0 slowly.

**We do not plan to interop with .NET Framework as this is legacy and no one uses it for modern .NET development anymore.**

### Use K&R Brace style (Newline braces)

To achieve a much more readable code, we use [K&R brace styles](https://en.wikipedia.org/wiki/Indentation_style#K&R_style), which is the newline brace style usually enforced by Visual Studio (except Code). We will not accept patches that uses "One True Brace" style (aka JavaScript-style braces/ after-statement braces).

### Tabs vs Spaces

We use spaces. If you complain about it on GitHub issues, it will be closed indefinitely. This is not a matter of discussion as this is what we've been using already.

### Variable naming

Variables should be named properly and should represent which it would be used for. For example if it's a byte stream from a camera, you can use `cameraStream`.


### Inclusive Language

While we try to be inclusive as possible, there won't be any discussions about the usage of "blacklist" and "whitelist", or something similar because we allow those words as they do not cause any kind of harm anyways. You're a grown up, stop taking things literally, and do some research before you mark something as derogatory or racist. You have no right to speak for  a "oppressed" population if you're not even a member of one.

## Conclusion

I hope this covers almost everything about what you need to keep in mind when contributing to holotrack. If you have any questions, please don't hesitate to reach out to our [Discord](https://discord.gg/3yMf3Y9).

Have fun and code on!