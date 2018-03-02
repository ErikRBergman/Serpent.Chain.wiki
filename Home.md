# Welcome to the Serpent.Chain wiki / documentation!

This is just started and nothing I myself would like to read.

## Introduction
Serpent.Chain started as a part of [Serpent.MessageBus](https://github.com/ErikRBergman/Serpent.MessageBus) as a way to customize the behavior of the message bus subscriptions. 
I found out that I and other people were not that interested in message bus functionality, but rather wanted to use it's the decorators.

Serpent.Chain is a package that allows you to add various common cross cutting concerns (decorators) to your code with little effort. Serpent.Chain contains a set of decorators that you (I) use rather often in stand alone ASP.NET Core Windows Services, Azure Service Fabric services and ASP.NET Core web applications/api's.

Serpent.Chain allows you to code with a rather fluent coding style to allow you to write compact readable code with powerful functionality in a single line / statement, and improve readability.

For example, you can easily parallelize, retry after a period of time, limit throughput, limit access to a service based on a key and much more.

## How to install
If you use Visual Studio, open the NuGet client for your project and find `Serpent.Chain`.

or

Open the `Package Manager Console` and type:

`install-package Serpent.Chain`

To start using the chain, add
```csharp
using Serpent.Chain;
```

## Examples

### Simple example
```csharp

```


### Code example

#### Simple example



#### A more complex example
Let's say you have some online service and you want to send notifications to your customers. We'll use `SmtpClient` for this example but it could just as well be push notifications through Azure Notification hubs or anything else.

```csharp
public interface INotificationService
{
    Task SendNotificationAsync(NotificationData notification);
}
```

A "normal" implementation:

```csharp
public class NotificationService : INotificationService
{
    private readonly SmtpClient smtpClient = new SmtpClient();

    public Task SendNotificationAsync(NotificationData notification)
    {
        return this.smtpClient.SendMailAsync(
            new MailMessage(
                "noreply@serpent.chain", 
                notification.RecipientEmailAddress, 
                notification.Subject, 
                notification.Body));
    }
}

public async Task SendNotifications()
{
INotificationService notificationService = new NotificationService();

var recipients = new[] { "a@test.com", "b@test.com", "c@test.com" };

foreach (var recipient in recipients)
{
    await notificationService.SendNotificationAsync(
        new NotificationData
            {
                RecipientEmailAddress = recipient,
                Subject = "Your stay at the Rizzo Hotel",
                Body = "Welcome ..."
            });
```



* `.Append()` - Append a message for each message. Like LINQ `.Append()`.
* `.AppendMany()` - Append a range of messages based on an incoming message. Supports recursive unwrapping of trees and such.
* `.Branch()` - Split the chain into two or more parallel execution trees. 
* `.BranchOut()` - Branch the MHC tree into one or more MHC trees parallel to the normal MHC tree.
* `.Cast()` - Cast each message to a specific type.
* `.Concurrent()` - Parallelize and handle X concurrent messages.
* `.ConcurrentFireAndForget()` - Parallelize and handle X concurrent messages but does not provide delivery feedback and does not pass through exceptions.
* `.Delay()` - Delay the execution of the message handler.
* `.DispatchOnTaskScheduler()` - Have the messages dispatched on a new Task on a specified Task Scheduler. For example, to have all messages handled by the UI thread.
* `.DispatchOnCurrentContext()` - Have the messages dispatched to a new Task on the current Task Scheduler. For example, to have all messages handled by the UI thread.
* `.Distinct()` - Only pass through unique messages based on key.
* `.Exception()` - Handle exceptions not handled by the message handler.
* `.Filter()` - Execute a method before and after the execution of the message handler. Can also filter messages to stop the message from being processed further.
* `.FireAndForget()` - Spawn a new Task to execute each message.
* `.First()` - Only let 1 message pass through. Optionally based by a predicate (which is the same as `.Where().First()`).
* `.LimitedThroughput()` - Limit the throughput to X messages per period. For example, 100 messages per second. Or 10 messages per 100 ms.
* `.LimitedThroughputFireAndForget()` - Same as `.LimitedThroughput()` but break the feedback chain.
* `.NoDuplicates()` - Drop all duplicate messages by key. Duplicate messages are dropped.
* `.OfType()` - Only pass on messages of a certain type. 
* `.Prepend()` - Prepend a message for each message handled. Like LINQ `.Prepend()`.
* `.Retry()` - Retry after TimeSpan, X times to deliver a message if the message handler fails (throws an exception)
* `.Select()` - Change message message type for the remaining message handler chain. Like LINQ `.Select()`.
* `.SelectMany()` - Change message message type for the remaining message handler chain and extract messages from an enumerable. Like LINQ `.SelectMany()`.
* `.Semaphore()` - Limit the number of concurrent messages being handled by this subscription.
* `.Skip()` - Skip the first X messages. Like LINQ `.Skip()`.
* `.SkipWhile()` - Skip messages as long as the predicate succeeds. Like LINQ `.SkipWhile()`.
* `.SoftFireAndForget()` - Executes the synchronous parts of the next MHCD or Handler, synchronous but everything asynchronous is executed without feedback. 
* `.Take()` - Only let X messages pass through. Like LINQ `.Take()`.
* `.TakeWhile()` - Only let messages pass through as long as a predicate succeeds. The same as `.Where().Take()`. Like LINQ `.TakeWhere()`.
* `.WeakReference()` - Keeps a weak reference to the message handler and unsubscribes when the message handler has been reclaimed by GC
* `.Where()` - Filter messages based on predicate. Like LINQ `.Where()`
