# The Basic problem.
In any message based system you have shared functionality across applications.

The ability to send, receive, parse and process messages, is a technical
problem that should be centralized in a simple library.

KISSCPP provides a framework and an application level communications standard,
allowing developers to create message based systems quickly and easily.
It provides the major functionality for creating client-server applications in
C++, while allowing developers to focus on getting business rules implemented.

Take for instance, the two theoretical message based system as described in below:

1. **Distributed Message based system**

![Distributed Message based system](http://thelastcylon.github.io/kisscpp/dia/message_based_system_1.png "Figure 1")

2. **Message Broker based system**

![Message Broker based system](http://thelastcylon.github.io/kisscpp/dia/message_based_system_2.png "Figure 2")

Both these architectures have their own problem sets when dealing with code
maintenance and application deployment. Depending on the situation you are
facing, you could decide to use either one.

KISSCPP currently leans more towards solving the distributed message based
system. This will only be the case while a message broker using the KISSCPP
library, does not exists. This is currently in planning phase and will be
released as a separate project.

## Why not use Google's protocol buffers?

I wanted to, really, how awesome would it be to say I use Google's cool stuff :)
But there is the real world of business needs, a world where:

1. JSON is much better supported across a much wider programming and scripting
   language base. i.e. More people would be able to use JSON than protocol
   buffers. Think about it. KISSCPP based applications will need to interface
   with arbitrary systems. Using JSON has a much higher chance of success than
   protocol buffers ever would.
2. The documentation for protocol buffers, suggest that it's only really for
   message sizes up to 1 Mb. Seeing as I've worked in environments where the
   1Mb message size is routinely exceeded, I decided on using something more
   forgiving.
3. Having to re-compile and re-deploy components every time an interface changes,
   causes huge issues for all but the smallest of systems. Yes, interfaces
   don't change every day, but they change often enough to make the lives of
   all involved in the development process, a royal pain in the posterior.
4. Protocol buffers destroy any possibility of having templitized messages.

## Why not use CORBA?

1. Maintaining IDL files routinely becomes a mess. In the real-world,
   interfaces change just often enough to make this a problem.
2. Again, having to re-compile and re-deploy components every time an interface
   changes, causes problems. See my comments on protocol buffers.
3. CORBA destroys any possibility of having templitized messages.

## Why not use 0mq?

0mq lacks one huge feature: Persistence!
There are other issues with it, but persistence is the big one.

## Why not use GO?

GO is too young to know wither or not it will stick and become an industry
standard. If it does, that would be awesome, but I don't see a future where big
corporates are going to re-factor towards using GO for their server side
components.

# KISSCPP Standard Inter Process Communication.

As part of the standardization attempts in KISSCPP a decision was made to use JSON as a communications protocol.
Yes, there are more optimal protocols to use in terms of speed, and yes, there are better protocols in terms of human readability.

JSON however, is the best match for both speed and human readability.

## Is human readability important?

If your are a Computer Science student, your answer is probably: No.

If you've spent any amount of time trying to figure out the spaghetti code,
created by someone who left the company 3 years ago, your answer is probably:
Yes.

KISSCPP is meant to be used in the real world, by organizations that can suffer
a 15 millisecond delay in IPC speed, but can not suffer the three days debugging
time on an unreadable protocol.

All software needs debugging at some point, and as such, needs to be read by
humans.
i.e. Human readable comms protocols are important, and KISSCPP will provide.

This however, does not exclude the possibility of non-human readable protocols
being used in the future, if such becomes available in the boost property tree
tools.

## Reserved identifiers.

Within the context of JSON as a protocol, we need to standardize on a few
identifiers, in order to make sure we can handle communication basics.
Note:

_The **kcm** prefix, is shorthand for (K)iss(C)pp (M)essage. To prevent conflict between KISSCPP specific communications and your own application data, do not prefix any of your custom configuration variables with **kcm**._

| Identifier          | Required in                  | purpose/meaning         | Description                                                                                          | typical values       |
|---------------------|------------------------------|-------------------------|------------------------------------------------------------------------------------------------------|----------------------|
| kcm-cmd             | Request                      | Handler Id/Command      | A string, uniquely identifying the server handler to invoke.                                         | An arbitrary string. |
| kcm-sts             | Response                     | Status                  | Used in the response to indicate request status                                                      | Enumerated.          |
| kcm-erm             | Response: where kcm-sts != 0 | Error - message         | An error message                                                                                     | An arbitrary string. |
| kcm-hst             | instance of client class     | host                    | used by client class to indicate server host                                                         | An arbitrary string. |
| kcm-prt             | instance of client class     | port                    | used by client class to indicate server port                                                         | An arbitrary string. |
| kcm-client          | Request                      | A root node             | A root node for the id and instance of the requesting app                                            | Nothing              |
| kcm-client.id       | Requests                     | App identifier          | The id of the application. Typically set to the name of the compiled binary executable.              | An arbitrary string. |
| kcm-client.instance | Request                      | App instance identifier | The instance id of the application. Used to differentiate between multiple processes of the same app.| An arbitrary string. |

## Basic terminology

The diagram below provides a view on terminology problems I need to get out of the
way here. The phrase "Making a request." with respect to inter process
communication, could mean steps 1 through 6, or simply step 1 or even steps 1
through 3.

So, in order to make my life easier and improve understanding of documentation,
I'm going to use a simple convention, that uses this diagram, to get rid of all
the ambiguity with regard to talking about the various stages of inter process
communication at application level.

I'll be using the word IPCOM, followed by parenthesis, and the steps I'm
referring to, contained within the parenthesis.

i.e.

* IPCOM(1-2) would be referring to steps 1 and 2 on the diagram.
* IPCOM(1-5) would refer to steps 1 through 5, while 
* IPCOM(4) would refer to only step 4.

With that in mind, I'd now be able to say: IPCOM(1-6) and you'll instantly know
I'm referring to the _entire_ communication cycle.

![ipc figure 1](http://thelastcylon.github.io/kisscpp/dia/ipc_fig_1.png "Figure 1")
