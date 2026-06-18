# Scale From Zero To Millions Of Users — Hitesh Chaudhary English Style

## INTRO

Hey there everyone, my name is Piyush and welcome to a new video on this channel, and this video is all about how popular applicaitons design their system. Yes, we'll talk a lot about system design on this channel, so in case you are new and you like to know about system design as well as programming tutorials, hit that subscribe. I will keep on adding up many such videos.

So here's the scenario. You are sitting in an interview, marker in your hand, and the question comes up, "design a system for a million users." And you draw a box. Now here's where it gets interesting. You know the words. Load balancer, you have heard it. Cache, you know it. Sharding, CDN, replication, all of these terms are sitting right there in your head. And that is actually the problem. Because knowing the name of a thing and knowing why your system needs it right now, at this specific moment, when this specific problem shows up, those are two completely different things. And I'm totally okay, totally fine if you are in that spot, because honestly, most people are. You can define a load balancer perfectly and still not be able to tell me what problem forced you to add one in the first place.

Here's the thing about system design. Every single component you add, every load balancer, every cache layer, every shard, it exists because something broke. There was a real problem, and that component was the fix. The moment you understand what problem each piece is solving, and in what order those problems actually show up, everything clicks. You stop memorizing components and start reasoning about systems.

So in this video, I am not going to define these things for you, you already know them. What I am going to do is show you the exact problem that forces each one in, in the order a real system hits them. First, I'll show you what breaks and when. Then I'll walk you through what you add to fix it, and why that specific fix and not something else. And by the end, don't you worry, you will not just know the components, you will know exactly when to draw each one on that whiteboard and why. So let me take you through it step by step.


## POINT 1 — Everything on one box

All right, so let's start where every system actually starts. One machine doing everything. And this works absolutely fine, right up until the moment it doesn't.

So right now everything lives on a single box. Your web app, your database, your cache, all of it sitting on the same machine. And I'll be honest, every project I've shipped started exactly here, and for a while it genuinely works.

Now let me walk you through what actually happens when someone uses it. A user types your domain in the browser, let's just say api.mysite.com. Now for the network, this name means nothing yet. So it goes out to DNS, and DNS is a paid service that you rent from someone else, it is not running on your box. DNS gives you back an IP address, something like 15.125.23.214. Now the browser knows where to knock. It fires an HTTP request straight at that IP, your server answers, and back comes a page or a chunk of JSON. Simple as that.

And by the way, two kinds of clients hit you here. One is a web app, where the server runs your logic in something like Java or Python, and ships HTML and JavaScript for the browser to draw. The other is a mobile app, which skips the HTML and just speaks HTTP, and gets JSON back. So you ask it for GET /users/12, and you get a user object, the id, the name, the address, the phone numbers.

So one box, answering everything. It holds up nicely, until the real users show up. And then it stops.

---

### CTA 1 — Free lead magnet (after Point 1)

By the way, before we go further, we are starting at one server and from here every step is going to bolt on a new piece. So if you don't want to keep pausing to take notes, I have made a free one-page scaling cheat sheet that lays out this whole path in order, every layer, where it shows up and why. Link is in the description. Highly recommended, just grab it and sketch along with me as we go.

---

## POINT 2 — Pull the database off the server

So the real users show up, and the box buckles. Now here's the thing, the very first fix costs you almost nothing, but it is the one decision that quietly sets up everything else.

Just think about what that single server was actually doing. It was running your web app and holding your database, both on the same hardware, both fighting over the same memory and the same CPU. So when traffic spikes, your web side wants more room. When you are writing a lot of data, your database wants more room. And on one box, you simply cannot give both of them what they want at the same time. You are stuck.

So what I do is, I pull them apart. The web app goes on its own server, this is your web tier, and it handles the requests coming from browsers and phones. The database goes on its own server, this is your data tier. And now, this is the good part, I can grow each one on its own. More traffic? Add web servers. More data? Give the database a bigger machine. They stop fighting over the same box.

And while I am here, I also pick what that database actually is. Now my default, just trust me on this, is relational, SQL, something like MySQL, Postgres, or Oracle. Data lives in tables and rows, and you can join across them. People have been running these in production for forty years, so for most apps, it is a safe bet.

I only reach for NoSQL, like Cassandra, DynamoDB, or Neo4j, when I have a real reason. Maybe I need super low latency. Maybe my data doesn't fit neatly into tables. Maybe I'm only reading and writing simple stuff like JSON. Or maybe I'm storing a massive amount of data. And remember, these usually cannot do joins. So unless one of those is actually true for you, stay on SQL.

---

## POINT 3 — Bigger box vs more boxes

Okay, so now you have two servers instead of one. But the moment you go to grow either of them, you hit a fork, and this fork decides almost every other choice in this video.

So option one, growing the box. This is called vertical scaling. You take the server you already have and you just give it more power, more CPU, more RAM. And honestly, this is the easy answer, that's the whole appeal. Nothing in your code changes, you just rent a bigger machine. But here are the cons, and remember, system design is always about pros and cons. First, there is a hard ceiling. There is a limit to how much CPU and RAM you can cram into one machine, and once you hit it, you are stuck. Second, there is no backup. Everything is sitting on that one server, so the day it dies, your whole site goes down with it.

Option two, adding more boxes. This is horizontal scaling. Instead of one big server, you keep a pool of them, and you bring in more as the traffic grows. No ceiling, because you can always add one more. And if one falls over, the rest just keep serving people.

So in most of the cases, when you are small, vertical is totally fine. But once you are running at real scale, you go horizontal. And just remember this, that one choice is the reason for almost everything else we are going to do, the load balancers, the database replicas, keeping your servers stateless. All of it exists because you decided to add servers instead of growing just one.

---

## POINT 4 — A load balancer in front

So you went wide, you added a second web server. But guess what, you just created a problem you didn't have with one box, and this is the kind of problem that bites you at 2 in the morning.

So here's the thing. If clients connect straight to your servers by their public IPs, you are basically hand-picking one server. And the moment that one breaks, those users hit an error page, while everyone else is perfectly fine. There is nobody in the middle making that decision for you.

And this is exactly where the load balancer comes into the picture. You put it in front, and now every single request hits it first. It spreads the incoming traffic evenly across all the web servers in its pool, so no single box gets buried. And the clients, they only ever talk to one public IP, the load balancer's IP. The servers behind it are not reachable from the internet anymore. The load balancer talks to them over private IPs, the kind that only work between machines on the same internal network, which, by the way, also makes them a lot harder to attack.

Now look at what this buys you. Server 1 goes down? Traffic just flows to server 2, the site stays up, and you quietly slot in a fresh healthy server. Traffic spikes past what two boxes can handle? You just add more servers to the pool, and the load balancer starts routing to them automatically. So now your web tier has no single point of failure. Beautiful.

---

## POINT 5 — Replicate the database

So the web tier can now lose a server and just shrug it off. But drop down one layer, and you'll see there is still a single box sitting there, where one bad day takes the whole site with it. So let's fix that.

The fix is replication, and the usual shape is master and slave. So the master takes all the writes, your inserts, your updates, your deletes. The slaves get copies of that data from the master, and they only handle reads. And remember the 80-20 kind of thing, most apps read far, far more than they write. So you usually end up with one master and a whole row of slaves sitting behind it.

So what does this buy you? A few things. One, reads get spread across all those slaves and run in parallel, so it's faster. Two, your data now lives in more than one place, so it survives. And three, the site stays up even when a database falls over.

Now let me walk you through the failure cases, because this is where it gets interesting. Let's just say a slave goes down. No problem, reads just route to the other healthy slaves, or to the master for a moment, and a fresh slave gets spun up to replace it. But what if the master goes down? Then you promote one of the slaves to take its place, and you spin up a new one. And by the way, in the real world, this promotion is a little bit messier, because the slave you promote might be missing the last few writes, so recovery scripts have to fill that gap. But the point is, now your redundancy reaches the data tier too.

---

## POINT 6 — Cache and CDN for speed

Okay, so now your system survives servers dying. But here's the thing, reliable and fast are two completely different things. And right now, this system is slow, for two completely separate reasons. Let me walk you through both.

So the first reason. Every single page load goes straight to the database, and the database is the slowest, most expensive thing you own. The same handful of queries run over and over, thousands of times a second, and the database does real work every single time. So what do I do? I put a cache in front of it. Now a cache is just a small, fast layer that lives in memory, between the web server and the database. Think of it like McDonald's, they don't start making the burger when you walk in, they keep some ready. Same idea. So when a request comes in, the web server asks the cache first. If the data is sitting there, that's a hit, and it comes back almost instantly. If it's not there, that's a miss, so the server goes to the database, grabs the answer, drops a copy into the cache for next time, and then hands it back. This pattern is called read-through.

Now a few things you have to get right with a cache, and these come up in interviews a lot. One, only cache stuff you read a lot but change rarely, otherwise you are caching for nothing. Two, give every entry an expiration time, a TTL. Too short, and you're hitting the database constantly anyway. Too long, and people see stale data. Three, keep the cache and the database roughly in sync. Four, don't run a single cache server, because then it becomes one more thing that can take your whole site down. And five, the cache fills up eventually, so you need a rule for what gets thrown out. The most common one is LRU, least recently used, it just drops whatever nobody has touched in a while. And by the way, if you want, I can do a whole dedicated video just on caching, let me know in the comments.

Okay, so that's the database fixed. Now the second reason, and this one is physical. Your static files, the images, the CSS, the JavaScript, the video, all of it lives on your server, and your server is in one place. So a user on the other side of the planet has to wait for those bytes to cross an ocean. For a big image, that's real, noticeable lag, and your code can do nothing about the speed of light. So I put those files on a CDN. A CDN is just a network of servers spread all over the world, and each one keeps a cached copy of your static content close to the people near it. So when someone asks for image.png, the nearest CDN server answers. If that server doesn't have it yet, it pulls the file once from the origin, which might be your server or a bucket like S3, caches it with a TTL, and then serves everyone in that region from its own copy until the TTL runs out.

And again, pros and cons. A CDN costs money, so only push your popular assets onto it, not everything. Set a sensible expiry. Plan for what happens if the CDN itself goes down. And when you actually change a file, don't wait for the cache to expire, just version it, image.png becomes image.png?v=2, and that forces the new copy out everywhere.

So now, look at this, the slowness is gone on both fronts. Static files come from a CDN sitting near the user, and the database is doing a fraction of the work, because the cache is absorbing all those repeat reads.

---

### CTA 2 — Free lead magnet (after Point 6)

So we are now six layers deep, and honestly, this is usually the point where it all starts blurring together for people. So if you want the clean version, that free scaling cheat sheet in the description has every layer we have covered so far, all on one page, in the exact order they show up. Pull it up next to you, and then let's keep going.

---

## POINT 7 — Make the web tier stateless

So it's quick now, finally. But here's the thing, quick and scalable are not the same promise. And there is one thing buried inside your servers that is blocking you from freely adding more of them. Let me show you.

So right now, state is in the way. A stateful server hangs onto your data between requests. Let's just say your session lives on Server 1. The moment your next request lands on Server 2, that server has no idea who you are, so it logs you out. Now you can patch this with sticky sessions, where the load balancer pins you to Server 1 every single time. But now Server 1 is special. And if it fills up, or it dies, or you just want to take it offline for a bit, you have a mess on your hands, because real users are stuck to that one box.

So the fix is simple. Pull the session state out of the web servers, and put it in a shared store. A relational database, Redis, or a NoSQL store, all of them work, and NoSQL is a common pick because it scales without much fuss. So now, the moment every server reads session data from that one shared place, the servers stop being special. Any request can hit any server. So I can spin up ten servers when traffic spikes, and kill them when it quiets down, and nobody gets logged out. That's the whole game.

---

## POINT 8 — Spread across data centers

So inside one region, you can now add and kill servers all day long. But here's the catch, it is still one region. And one fine day, that whole region can go dark, all at once.

So what do you do? You run more than one data center. In normal operation, I route people with geoDNS, which just resolves my domain to an IP based on where the user is. So someone in New York lands in US-East, someone in California lands in US-West, and the traffic splits, let's just say seventy percent east, thirty percent west. Everyone hits a center close to them, so it stays fast. Now let's just say US-West catches fire and goes offline. No problem, I send a hundred percent of the traffic to US-East, and most users never even notice.

Now this sounds very clean, but let me be honest, three things get hard here. First is traffic redirection, geoDNS has to actually send people to the nearest healthy center. Second is data synchronization, and this is the nasty one. Users in different regions read and write to their own local database and cache, so on a failover, traffic can land in a center where that user's data simply isn't there. The usual fix is to replicate data across your centers, the way Netflix runs asynchronous multi-data-center replication. And third is testing and deployment, you have to test in every location and use automated deploy tools, so all your centers stay identical. Because the moment one of them drifts out of sync, your failover breaks.

---

## POINT 9 — Decouple with a queue (and start watching it)

So you are global now, multiple data centers, the whole setup. But here's the thing, the next wall is not the kind you can fix by just adding more servers. This one needs a different shape of system.

So you decouple the pieces, and the main tool I reach for here is the message queue. Now a message queue is just a durable buffer that lets two parts of your system talk without waiting on each other. One side, the producer, creates a message and drops it on the queue. The other side, the consumer, pulls messages off and acts on them. And the whole point, just remember this, is that they stop depending on each other in real time. The producer can drop a message even if the consumer is buried or completely down. And the consumer can keep working through messages even when the producer is offline.

Let me give you a real example so you never forget this. Think about photo editing. Cropping, sharpening, blurring, all of this is slow. So if I do that work inside the web request, the user just sits there waiting, staring at the screen. Does the user need to wait for that? No. So instead, the web servers publish a photo job to the queue, and separate worker processes pick those jobs up and grind through them in the background. And now both sides scale on their own. Queue backing up? Add workers. Queue sitting empty? Pull workers off. Simple.

And one more thing. The moment you are running at this size, three things you used to skip become non-negotiable. One, logging, so you can actually see your error logs, ideally pushed to one central place instead of scattered across boxes. Two, metrics, the host-level ones like CPU, memory, disk I/O, the aggregated ones like how a whole tier is doing, and the business ones like daily active users and revenue. And three, automation, continuous integration plus automated build, test, and deploy, so problems get caught early and your developers are not stuck doing everything by hand. Because, as I always say, if you cannot measure it, you cannot improve it.

---

## POINT 10 — Shard the database, and the wrap

So everything in front of the database is now scaled and watched. Which leaves us with one last piece that is still buckling under all of it. And this is the one you cannot just clone your way out of.

So here's the thing. As your data grows, even a database with read replicas runs out of room. You can keep buying a bigger box, but vertical scaling the data tier hits a wall really fast. There is a ceiling on how much one machine can hold, that machine is now a single point of failure for everything, and the cost climbs faster than the capacity does. So at some point, a bigger server just stops being an option.

So you scale sideways instead, and this is called sharding. You split one big database into smaller pieces called shards. Every shard runs the same schema, but each one holds a different slice of the rows. And you decide where a row lives using a sharding key. Som