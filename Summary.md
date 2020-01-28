Mars Colony turned out to be just as i have thought. It is a very oversimplified simulator, that with current test interface is not very intertesting to play yet it is not easy to maintain the Colony correctly. 
It points out basic difficulties in keeping Colonizers alive.

Most business related things are done, even though I changed the way that some of them work, for example by removing Resources and replacing them with Items.

When it comes to the code it solid, but few things could be done better. 

For example actions could rely on a Template Method pattern. Then each action would use it's own class that would be cleaner than putting all Engineer-related actions into Engineer class.

Stats system turned out to be not that useful - it could have been much simpler. For sure it is more suited for bigger simulators.

Keeping everything encapsulated makes it harder to break the code. Although introducing automatic nUnit tests would guarantee that nothing gets broken after a major update.

Keeping project in git repository allowed me to roll-back couple of times to previous version, that saved a lot of time.

All in all I would call this project a success, as I have learnt some new techniques of coding.