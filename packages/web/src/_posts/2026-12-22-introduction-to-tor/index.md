---
title: An Introduction to Tor
# title: A Deep Dive on Tor
description: Learn how the Tor protocol works, how onion services provide bidirectional anonymity, and some of the limitations of anonymity networks.
categories: [security, cryptography, privacy]
keywords: [tor, tor protocol, anonymity, privacy]
thumbnail: ./images/tor.png
layout: mathPost
lastUpdated: 2026-12-23
---

If you've spent any amount of time on social media or forums, you've probably heard about Tor and how it can allow you to browse the web anonymously. Or maybe you already use it and encourage others to do the same, perhaps without fully understanding what it actually does (and doesn't) do. I have to admit it sounds a bit too good to be true, especially in a world where everything is constantly surveilled and every data point about you is collected and stored in data centers.

Tor is neat, but too many people blindly trust that it works without understanding how or _why_ it works (and the many ways it can fail). This can lead you to develop a false sense of security and compromise your anonymity, defeating the purpose of using Tor. That's why I wanted to write this article: to teach you about Tor and its underlying principles, by teaching myself first. I hope you learn something new!

{% aside %}
This type of content takes me months to research and publish, but it will always be free. If you find this article helpful and can afford to do so, please consider making [a small donation](https://buymeacoffee.com/hovhadovah) to support future content. Thank you!
{% endaside %}

## Prerequisites

This article will be easier to read if you understand the following concepts:

- Symmetric cryptography and the key exchange problem.
- Asymmetric cryptography and its uses in encryption and certification.
- How the Diffie-Hellman algorithm solves the key exchange problem.
- Transport Layer Security and how it facilitates key exchange.

In any case, I've provided a brief review of each topic below. Feel free to [skip this section](#introduction-what-is-anonymity) if you're already familiar with these topics.

{% details "Symmetric cryptography and the key exchange problem" %}
In the physical world, a key can open and close a single lock. In the digital world, there's an analogous concept known as <dfn>symmetric cryptography</dfn>, where you generate a single cryptographic key that can be used to both encrypt and decrypt messages. The main problem with symmetric encryption is that you need a secure way to share the key with others so you can communicate secretly with each other. But how are you supposed to share the key over a public connection in the first place? The intended recipient will get the key, but so will anyone else observing the network. So which came first, the encrypted message or the key? Formally, this is known as the <dfn>[key exchange problem](https://en.wikipedia.org/wiki/Key_exchange)</dfn>. Today, there are two ways of solving it: asymmetric cryptography, and the Diffie-Hellman algorithm.
{% enddetails %}

{% details "Asymmetric cryptography" %}
One way to solve the key exchange problem is a technique known as <dfn>public-key (asymmetric) cryptography</dfn>, where you generate two keys (rather than just one) that are mathematically related to each other:

1. Private key: kept secret and never shared with anyone.
2. Public key: can (and should) be shared with others.

Importantly, the private key can't be trivially derived from just looking at the public key. However, anyone who wants to send you secret messages can encrypt their messages with your public key, and only you will be able to decrypt them with your matching private key. Likewise, you can encrypt your response with the sender's public key, and only they would be able to decrypt it with their private key.

Another use of public-key cryptography is in certification, where you sign a hashed version of your message with your private key and include the signature as part of your payload; anyone who has your public key can verify that the message came from only the person who holds the corresponding private key (you). This is how digital certificates work.

One problem with public-key cryptography is that it's not ideal for encrypting sessions since all your past encrypted messages could be decrypted en masse if someone were to get their hands on your private key, violating the principle of [forward secrecy](https://en.wikipedia.org/wiki/Forward_secrecy). Instead, it's safer to use symmetric encryption with _short-lived_ keys that are generated via a key exchange algorithm and discarded once a session ends. But that brings us right back to where we started: How do you share those symmetric keys with someone without leaking them to others who may be listening in on your connection?
{% enddetails %}

{% details "The Diffie-Hellman algorithm" %}
The modern solution to the key exchange problem is the <dfn>Diffie-Hellman algorithm</dfn>, named after its creators Whitfield Diffie and Martin Hellman. It uses the mathematical properties of remainders and large prime numbers to ensure that two machines can generate the same secret number independently just by exchanging a few input numbers publicly, all in a way that makes it computationally difficult for bystanders to produce the same number (at least with current hardware and known methods, at the time of this writing). The output is then used to generate an <dfn>ephemeral (short-lived)</dfn> symmetric key that the two machines can use to encrypt and decrypt their messages. If you're curious how/why the math works, I've previously written proofs of it in this article: [Modular Arithmetic and the Diffie-Hellman algorithm](/blog/modular-arithmetic-and-diffie-hellman/).
{% enddetails %}

{% details "Transport Layer Security (SSL/TLS)" %}
Today, the Diffie-Hellman algorithm is most commonly implemented in the Transport Layer Security protocol (TLS, formerly known as SSL) and is sometimes referred to as a [cryptographic handshake](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/). After connecting via a reliable transport protocol (such as TCP), two machines will decide on a cryptographic cipher to use and then generate a shared private key with that cipher. From that point onward, the two machines can communicate securely. Any software can implement TLS, but you're probably most familiar with it on the web, where it's implemented in HTTPS and is the reason why your browser displays a lock symbol on "secure" websites. Some messaging apps like Signal also use TLS to encrypt network packets in transit.
{% enddetails %}

With that background out of the way, we're ready to learn how Tor works.

## Introduction: What Is Anonymity?

When it comes to protecting ourselves on the web, we typically care about two related but distinct problems: data privacy and, perhaps to a lesser extent, anonymity. But what exactly is the difference, and how are they achieved?

With privacy, the main goal is to prevent others from reading our data. For example, maybe Alice wants to talk to Bob about a sensitive matter through a public connection that Eve could be listening on. In this scenario, Alice might be less concerned about eavesdroppers knowing _who_ she is than _what_ she's saying. On the modern internet, this is commonly achieved with SSL/TLS and key exchange algorithms, allowing Alice and Bob to encrypt their messages so others listening in on the conversation can't read what they're saying (unless attackers gain direct access to either machine or their respective keys).

However, privacy doesn't imply anonymity. For example, while your Internet Service Provider (ISP) can't actually read the data returned on TLS connections because those network packets are encrypted between your machine and an external server, they _can_ still see which servers you connect to, and those servers can see your IP address. Additionally, those servers can track your online identity and behavior with cookies (e.g., from advertising networks) and device fingerprinting. Thus, you're rarely anonymous on the internet, [even in incognito mode in browsers](https://support.mozilla.org/en-US/kb/common-myths-about-private-browsing).

![Private window: Firefox clears your search and browsing history when you close all private windows. This doesn’t make you anonymous.](./images/private-browsing.png)

Most users are okay with this, but there are also good (and, admittedly, bad) reasons why someone would want to remain anonymous on the internet. Here are just a few reasons why online anonymity is a good thing:

- It makes it difficult for people to harass, stalk, or retaliate against you in real life, based on the things you say or do online.
- It allows people governed by repressive regimes to access information from the outside world so they can work on improving their own lives.
- It removes bias from online interactions and discussions, since people can't dismiss your ideas simply because they don't like you.
- It makes it harder for websites to discriminate against you with [surveillance pricing](https://en.wikipedia.org/wiki/Surveillance_pricing) and other forms of predatory marketing.

After considering this problem for a while, you might realize that your anonymity is only compromised in a meaningful way if someone knows both of the following:

1. _Who_ you are (IP address), and
2. _What_ content you're accessing.

If someone only knows your IP address, that alone does not tell them anything meaningful about what you're doing on the internet. Conversely, if someone knows that `example.com` was accessed but can't trace that request back to anyone in particular, then they (generally) can't act on that information in any useful way.

With that in mind, one way to protect your anonymity online is to send your request to a trusted proxy server that eventually forwards your request on your behalf to the destination, encrypting your connection through one or more intermediate servers. This way, the initial server that knows who you are (and that you hopefully trust) is different from the final server in the chain that knows what's ultimately being requested. In fact, this is an oversimplified explanation of how virtual private networks (VPNs) and anonymity networks like Tor work. While imperfect and vulnerable to certain types of attacks, these technologies do make it harder to trace a request back to you compared to just browsing the web normally.

In this article, we'll specifically look at Tor to understand how it works, how onion services provide bidirectional anonymity for both users and servers, and some of the limitations of anonymity networks.

{% include "toc.md" %}

## Onion Routing

Alice and Bob want to communicate, so they connect, perform a TLS handshake, and negotiate a shared private key. This scenario is analogous to requesting content from a web server via the publicly accessible internet (clearnet):

1. Bob (the web server) knows who Alice (client) is and what content she requested.
2. Eve (e.g., ISP) can see that Alice contacted Bob but can't decrypt their messages.

But what if Alice doesn't want Bob to know who she is, while still communicating with him?

The first solution to this problem was developed by [U.S. naval researchers in the 1990s](https://thereader.mitpress.mit.edu/the-secret-history-of-tor-how-a-military-project-became-a-lifeline-for-privacy/) to protect American military personnel, and it came to be known as <dfn>onion routing</dfn>. This technique uses layered encryption and proxying to ensure that any server in the network only knows who you are or what you're saying, but not both. As previously discussed, this is the key to communicating anonymously over the internet. We'll soon take a closer look at how onion routing works, but in brief: Onion routing achieves this by encrypting your message with multiple keys and passing it between servers known as <dfn>onion routers</dfn> (also known as relays or nodes), which collectively form a randomly assembled <dfn>circuit</dfn> for a particular session.

![Diagram of communication on a three-hop circuit. In the first step, the client sends a request over a circuit to the exit node. In the second step, the client receives a response from the exit node.](./images/tor.png)

When constructing a circuit, the client uses the Diffie-Hellman algorithm to negotiate one key with each server. The client's request is then encrypted with each key to form a layered message that resembles an onion:

```
request_body = key1(key2(key3(message)))
```

Each router can only decrypt the layer of the message that was encrypted with the key that it negotiated with the client. In each "hop", a Tor router peels back the outermost layer of the encrypted message and forwards the remaining encrypted portion to the next recipient in the chain. This process repeats until the exit node fully decrypts the innermost message and acts upon it. On its way back to the client, the response is re-encrypted by each relay. Since the client possesses all three keys, it can decrypt them one by one to read the response. Additionally, each router in a circuit can only see one step behind or ahead of itself, so it only knows who contacted it (previous hop) and whom it should contact next. With this design, a request can't be trivially de-anonymized from its origin all the way to its destination.

The client stays anonymous by only directly communicating with the first router in the chain, known as the <dfn>guard node</dfn>, who acts as a sort of liaison that passes encrypted messages back and forth. Only the guard node knows your IP address, and only the last router in the circuit (<dfn>exit node</dfn>) knows what you're asking it to do since it's the only node with the key to the innermost encrypted layer of this "onion". If a bad actor only controls one of these two routers, he will only ever know who you are or what you said, not both.

{% aside %}
Your ISP and network administrators can still see that you're connecting to the guard node. In some cases, this can be enough to de-anonymize your network activity, especially if you're one of only a handful of people who connected to it from your area. We'll explore this limitation later.
{% endaside %}

{% details "How do you negotiate a key with the middle and exit nodes?", true %}
If the whole point of onion routing is to protect your identity from the exit node, how can you even negotiate a shared key with it in the first place? We'll learn how this works shortly, but the basic idea is that you won't talk to the exit (or middle) node _directly_; instead, the guard node will facilitate the initial key negotiation between you and the other two nodes in the circuit, sort of like how a friend might pass a note back and forth between two people in class. This is why it's called the guard node: It's the only node in the circuit that knows your true identity. Importantly, the guard node won't be able to generate the same key despite seeing the information you and the other nodes are exchanging.
{% enddetails %}

In our scenario, instead of revealing her identity to Bob directly, Alice contacts her trusted friend Eve and uses her to gain access to Bob while hiding her own identity from Bob. A simplified version of onion routing works like this:

1. First, Alice connects to Eve and negotiates a shared symmetric key with her (let's call it `k1`) so that she and Eve can communicate securely.
2. Then, Alice asks Eve to invite Bob to their conversation in a three-way link: Alice will send messages to Eve, and Eve will pass them along to Bob.
3. Alice anonymously negotiates `k2` with Bob via her connection to Eve. Despite the fact that Eve can see all their communication passing through her, she can't generate the same `k2` thanks to the rigor of the Diffie-Hellman algorithm.
4. Finally, Alice sends `k1(k2(message))` to Bob via her connection to Eve.
5. Eve decrypts the outer layer with `k1` and forwards `k2(message)` to Bob.
6. Bob decrypts the inner layer with `k2` and reads the message to know what to do.
7. Bob encrypts his response with `k2` and passes it back to Eve.
8. Eve encrypts her response with `k1` and returns it to Alice.
9. Alice decrypts each layer to reveal the response.

{% aside %}
For now, we'll stick with this simplified model. In a later section, we'll look at some of the problems with circuits that only have two routers.
{% endaside %}

### Tor

By itself, onion routing is just a technique for preserving a user's anonymity. Today, the most popular implementation of it is [Tor](https://www.torproject.org/): a protocol for a decentralized, global network of volunteer-operated servers. Tor is often referred to as an "overlay" network since it's basically a network of servers that sit _on top of_ (or in front of) the internet, allowing users to indirectly and anonymously access online content.

It's worth disambiguating the Tor protocol itself from Tor _software_. As a protocol, Tor just specifies how clients and servers can communicate with each other, such as what message formats to use or how to implement encryption. Anyone can write Tor software that complies with the specification, in any programming language. To actually _use_ Tor, you need one of two things, depending on what you're trying to do:

- Tor _client_ software, if you're an end user who wants to access content via Tor.
- Tor _server_ software, if you want to [host your own Tor relay](https://community.torproject.org/relay/) that services requests.

Below is an example of a circuit in [Tor Browser](https://www.torproject.org/download/), a free Tor client built on top of Firefox:

<figure>
  <img src="./images/tor-circuit.png" alt="Inspecting a circuit in Tor Browser shows three nodes: Norway (guard), Germany (middle), Austria (exit)." />
  <figcaption>The IP addresses of Tor nodes are not secret, so I have not redacted them from this screenshot. In fact, their IP addresses are intentionally listed in a public directory that anyone can access. See <a href="https://consensus-health.torproject.org/consensus-health.html">Tor Consensus</a>.</figcaption>
</figure>

While Tor Browser is a popular client that makes it easy to browse the internet over Tor using a familiar GUI, you technically don't need a web browser to use Tor. Remember, Tor just specifies how a client can communicate with a circuit of relays; it doesn't care _what kind_ of software you use to send your requests. For example, you could just as well send `curl` requests over Tor, such as with [`torify`](https://linux.die.net/man/1/torify). See ["How To: Using Tor From The Command Line"](https://justhackerthings.com/post/using-tor-from-the-command-line/) for a guide on how to do that.

{% details "Why not just use a VPN?", true %}
What I've described so far sounds a lot like how VPNs work, and it (basically) is, with some important differences. First, not all VPNs encrypt your traffic since it slows network responses and can frustrate paying customers, but many of them do. The more important difference is that Tor is a _decentralized_ network because nodes are not operated by any single company or entity (that's the idea, at least): They're run by volunteers all around the world. Each Tor node complies with the Tor spec so that no single server can know both your identity and what you're requesting, and anyone with enough network bandwidth can host their own Tor nodes. By contrast, a VPN owns all of its infrastructure, so unless it uses a zero-logging policy, it could see all of your unencrypted traffic. That's not to say that you shouldn't use or trust VPNs, but if you do, you better pick one that's audited by third parties.
{% enddetails %}

### Layered Encryption

Within a Tor circuit, a connection between any given pair of machines is known as a <dfn>[channel](https://spec.torproject.org/tor-spec/channels.html)</dfn>, and channels always use TLS for link-level encryption of network packets. This is referred to as the <dfn><a href="https://spec.torproject.org/glossary.html#link-handshake">link handshake</a></dfn> in Tor, but it's not a concept unique to Tor: For example, nearly every modern web server uses link-level encryption as part of HTTPS, and any piece of software can implement TLS.

However, Tor data is encrypted not only at the link level but also at the _message_ level, as part of a separate <dfn><a href="https://spec.torproject.org/glossary.html#circuit-handshake">circuit handshake</a></dfn>, where the actual message body of a client's request is encrypted before it's sent out, and the response bodies are also encrypted on their way back. This is the type of encryption we've been talking about so far with regard to Tor, and it's what we'll focus on for the remainder of this article.

While this design may seem redundant, these two types of encryption actually serve different purposes:

1. Link encryption protects _the Tor network itself_ from "outside" nodes along the routing path that may be trying to eavesdrop and read Tor message headers, which are unencrypted by design and could allow an adversary to figure out which circuit a message belongs to.
2. Circuit encryption protects _you_ (the client) via authentication, ensuring that a message can only be read by its intended recipient since they are the only other party with the decryption key. This way, third parties and even legitimate routers within your circuit can't read or alter a message before passing it along.

The Tor project has a helpful doc page on this:

{% quote "Tell me about all the keys Tor uses", "https://support.torproject.org/about-tor/how-tor-works/key-management/" %}
First, all connections in Tor use TLS link encryption, so observers can't look inside to see which circuit a given message is intended for. Further, the Tor client establishes an ephemeral encryption key with each relay in the circuit; these extra layers of encryption mean that only the exit relay can read the message. Both sides discard the circuit key when the circuit ends, so logging traffic and then breaking into the relay to discover the key won't work.
{% endquote %}

Without circuit encryption, anyone who intercepts your message—whether an outsider or a legitimate router within your circuit—would be able to read or modify an incoming message before passing it along to the next router, and both the client and the recipient would be none the wiser.

## How Tor Works

With all of that background out of the way, let's now take a more technical look at how Tor works: how to create a circuit, extend it to include additional routers, and finally communicate on the circuit to send and receive data.

### 1. Creating a Circuit

![Circuit creation in Tor. Client sends Guard a CREATE cell and Guard replies with a CREATED cell. Client and Guard node negotiate a shared secret key, k1. This key is then used to encrypt and decrypt all of their future communication.](./images/1-circuit-creation.png)

Once Alice and Eve complete an initial link handshake, Alice uses her Tor client software to create a circuit with Eve. She does this by sending Eve a special type of structured message called a <dfn>[Tor cell](https://spec.torproject.org/tor-spec/cell-packet-format.html)</dfn>, which is the only way that two parties can communicate with each other in Tor. Nearly every Tor cell has two parts, with some minor exceptions:

1. An unencrypted header: metadata that describes the type of cell and body.
2. An encrypted body: the actual data you want to send.

{% details "Why are headers unencrypted? Isn't that unsafe?", true %}
The header is unencrypted because it tells the recipient how to decrypt the body, as well as what the sender wants the recipient to do. If the header were encrypted too, then the recipient would have no way of knowing which of their many decryption keys to use when reading the message. It's like if I encrypted my phone number and asked you to call it without ever telling you how to decrypt it.

However, recall that the entire Tor cell will still be encrypted at the link level with TLS, so headers are really only "unencrypted" from the perspective of Tor routers _within_ a circuit. But from the perspective of an outsider eavesdropping on the network, everything is still encrypted.
{% enddetails %}

The first four bytes of a cell's header are a randomly generated number known as a <dfn>circuit ID</dfn>. This number identifies a specific channel between two machines in a Tor circuit; both machines can map this ID to other information in memory that they can later reference, such as which encryption key to use. In our example so far, Alice's connection to Eve will be identified by a circuit ID that Alice's Tor client software randomly generates. Note that circuit IDs need not be globally unique; they're only unique per connection within a circuit. That way, each machine can correctly identify which connection to use when responding (since you can open multiple channels with a single Tor node). By analogy, this is like if Alice sent Eve multiple different email chains; the circuit ID tells Eve which one to respond to.

{% aside %}
The term "circuit ID" is a bit of a misnomer since it suggests there's a single shared ID for the _entire_ circuit of `N` routers. In reality, this is a session ID that identifies a _specific_ client-relay or relay-relay channel _within_ a circuit.
{% endaside %}

The [command part of the header](https://spec.torproject.org/tor-spec/cell-packet-format.html#command) tells the recipient what they should do with the cell and how they should interpret the payload of the request. For example, as we'll learn in the next section, you can ask a server to extend a connection or relay some data to other servers further down the line.

In pseudocode, a cell might look like this, where `+` denotes concatenation:

```{data-file="A sample Tor cell"}
<cell> = circuitID + command + encrypt(data)
```

Back to our example: To kick things off, Alice sends Eve a specific type of cell known as a <dfn>[create cell](https://spec.torproject.org/tor-spec/create-created-cells.html)</dfn>, which says that Alice wants to start a circuit that begins with Eve as the guard node. Alice includes the two parts common to all Tor cells:

1. Header: `CREATE` command and a circuit ID (`c1`),
2. Body: her half of the input to the Diffie-Hellman exchange.

{% aside %}
**Note**: `CREATE/CREATED` are the original command names. The latest Tor spec uses `CREATE2/CREATED2`. See ["Creating and extending circuits"](https://spec.torproject.org/tor-spec/create-created-cells.html#creating-and-extending-circuits). In this article, I'm using `CREATE` as a more readable alias for `CREATE2` and "create cell."

In practice, commands are encoded as 8-bit numbers, not as string literals. However, I'll use string literals to make the examples clearer.
{% endaside %}

Unlike most other types of Tor cells, the body of a create cell is _not_ encrypted. For starters, it can't be because Alice and Eve haven't negotiated a key yet. That's what they're trying to do in this step, after all! But more importantly, the body doesn't _need_ to be circuit-encrypted—as we learned, the Diffie-Hellman key exchange was designed under the assumption that the inputs are already publicly visible.

{% details "How does Alice know that she's talking to Eve instead of an imposter?", true %}
There are [lots of keys involved in Tor](https://support.torproject.org/about/key-management/). The most important kinds of keys are ephemeral keys, which as we've discussed are used to encrypt messages passed between the client and onion router. This is the type of key that Alice and Eve are trying to negotiate in this first step.

However, onion routers also participate in public-key cryptography, where each server has a public-private key pair and publishes its public key in the global Tor consensus while keeping its private key secret.

{% quote "Tell me about all the keys Tor uses", "https://support.torproject.org/about-tor/how-tor-works/key-management/" %}
Every Tor relay has a public decryption key called the "onion key". Each relay rotates its onion key every four weeks. When the Tor client establishes circuits, at each step it demands that the Tor relay prove knowledge of its onion key. That way the first node in the path can't just spoof the rest of the path. Because the Tor client chooses the path, it can make sure to get Tor's "distributed trust" property: no single relay in the path can know about both the client and what the client is doing.
{% endquote %}

In the context of Tor, these public keys are called <dfn>onion keys</dfn>, and their primary use case is authentication to ensure that a client is communicating with the right routers.

In the example we've discussed so far, Alice:

1. First connects to Eve and performs a TLS handshake.
2. Sends Eve a [`CERTS`](https://spec.torproject.org/tor-spec/negotiating-channels.html#CERTS-cells) (certificate) cell challenging Eve to prove her identity.
3. If and only if Eve passes the test, Alice then sends her a `CREATE` cell.
{% enddetails %}

After parsing the header, Eve sees that this is a `CREATE` cell. Thus, she expects that the body will contain Alice's half of the Diffie-Hellman input, along with some other data that we don't care about for the purposes of this discussion. Eve then computes her own half of the Diffie-Hellman input and sends it to Alice via a Tor `CREATED` cell (again, `CREATED2` in the latest spec at the time of this writing). Just as before, the body of Eve's Tor cell response doesn't need to be encrypted because outsiders snooping on their conversation couldn't do anything with the key exchange material anyway.

Eve and Alice then independently complete the key exchange to both generate `k1`, a shared ephemeral key that they can use to encrypt and decrypt _all future Tor cells passed between their machines on this particular channel_. Now, Alice can safely send her messages to Eve by encrypting the bodies with `k1`, and Eve can later decrypt those messages with the same key, and vice versa. They now both have a shared ephemeral key `k1`, and only the real Eve could possess this key.

Since Eve may be a relay for multiple Tor connections from Alice, she associates `k1` with `c1` so that she knows to use `k1` for decryption when Alice contacts her again in the future with this circuit ID in the cell header. Alice's Tor client software also saves this ID. When Alice eventually requests that the circuit be terminated, everyone will discard their circuit IDs and keys.

The following quote is taken from the original Tor paper and summarizes the process I've described thus far. Note that the original authors chose to refer to the guard node as Bob, whereas I've chosen to name them Eve:

{% quote '"Tor: The Second-Generation Onion Router"', "https://svn-archive.torproject.org/svn/projects/design-paper/tor-design.pdf" %}
A user’s OP constructs circuits incrementally, negotiating a symmetric key with each OR on the circuit, one hop at a time. To begin creating a new circuit, the OP (call her Alice) sends a create cell to the first node in her chosen path (call him Bob). (She chooses a new circID $C_{AB}$ not currently used on the connection from her to Bob.) The create cell’s payload contains the first half of the Diffie-Hellman handshake ($g^x$), encrypted to the onion key of the OR (call him Bob). Bob responds with a created cell containing $g^y$ along with a hash of the negotiated key $K = g^{xy}$. Once the circuit has been established, Alice and Bob can send one another relay cells encrypted with the negotiated key.
{% endquote %}

{% aside %}
**Note**: You may notice the paper says that the client encrypts the create cell body with the guard node's public onion key. It totally can do this, and that's actually how the old spec used to work, but the modern circuit-creation algorithm doesn't require this.
{% endaside %}

So far, there's absolutely nothing anonymous about the communication between Alice and Eve. After all, they're directly connected to each other. But as we'll see in the next two sections, Eve will never know _what_ Alice is ultimately requesting at the end of the circuit, and the server on the other end of the circuit will never know _who_ Alice is. And that separation is what truly anonymizes her.

### 2. Extending a Circuit

![Circuit extension in Tor. Client sends Guard a RELAY_EXTEND cell. Guard sends Exit a CREATE cell and Exit replies with CREATED. Guard replies to Client with RELAY_EXTENDED.](./images/2-circuit-extension.png)

After Alice and Eve negotiate their shared key `k1`, Alice asks Eve to extend their conversation to involve another router: Bob. In other words, Alice wants Eve to contact Bob on her behalf and _relay_ her messages to him. Alice does this by sending Eve an aptly named <dfn>[relay cell](https://spec.torproject.org/tor-spec/relay-cells.html#relay-cells)</dfn>. Unlike most other Tor cells, a relay cell actually has two headers: An unencrypted header at the start (as usual), but also a secondary header within the encrypted body. This second header contains a relay sub-command along with some other metadata we won't worry about:

```{data-file="Relay cell"}
<relayCell> = circuitID +
              command +
              encrypt(relayCommand + metadata + data)
```

As its name implies, a <dfn>relay command</dfn> tells the recipient what _specific type_ of relay action you want to perform. In this article, we'll look at two types of relay cells:

- [`EXTEND`](https://spec.torproject.org/tor-spec/create-created-cells.html#EXTEND): extends a circuit to include an additional router (this section)
- [`DATA`](https://spec.torproject.org/tor-spec/opening-streams.html#transmitting): contains data that should be forwarded ([next section](#3-communicating-on-a-tor-circuit))

To kick things off, Alice sends Eve the following _relay extend_ cell:

```{data-file="Relay EXTEND cell"}
<relayExtend> = c1 + "RELAY" + k1("EXTEND" + metadata + data)
```

Here, `data` contains two essential pieces of information:

1. Bob's contact information (e.g., an IP address) so Eve knows how to find him.
2. Alice's portion of the Diffie-Hellman key exchange, to be shared with Bob.

Alice's goal is to eventually generate a shared key with Bob once the circuit has been successfully extended, which is why her payload includes her portion of the Diffie-Hellman key exchange material. Again, this may seem counter-intuitive since Eve can see that unencrypted data (and eventually also Bob's response), so you'd think she would be able to generate the same key on her end. However, the Diffie-Hellman algorithm guarantees that Eve can't generate the same key from the information that Alice and Bob share publicly (at least, not on current hardware).

{% aside %}
If the math part of this confuses you, I strongly recommend reading my article on the [Diffie-Hellman key exchange](/blog/modular-arithmetic-and-diffie-hellman/) to understand how—and more importantly _why_—this math works.
{% endaside %}

When Eve receives Alice's relay extend cell, she parses the circuit ID (`c1`) and uses it to look up the corresponding key (`k1`) that she previously memorized. Per the `RELAY` command, Eve expects to see a secondary header at the start of the encrypted body. Once Eve decrypts the body with `k1`, she'll indeed find the relay `EXTEND` command along with Bob's contact info and Alice's key exchange payload.

Eve respects Alice's request and contacts Bob on her behalf, sending him a `CREATE` cell with two pieces of information:

1. Header: A new circuit ID (let's call it `c2`) to identify Eve's connection to Bob.
2. Body: Alice's Diffie-Hellman exchange payload (passed along as-is).

Privately, Eve will map Alice's circuit ID `c1` (previous hop) to Bob's circuit ID `c2` (next hop) in both directions, forming a sort of "chain". That way, if Alice or Bob send Eve a message, she knows where to forward it. Bob will also memorize this Eve-Bob circuit ID so he knows how to contact Eve in the future if he ever receives a cell with that ID in the header. Importantly, Bob doesn't need to know (and _shouldn't_ know) the Alice-Eve circuit ID; likewise, Alice doesn't need to know the Eve-Bob circuit ID.

{% aside %}
Just like before, Eve does not need to encrypt the body of the create cell that she sends Bob.
{% endaside %}

When Bob receives Eve's create cell, he does three things:

1. He memorizes the circuit ID `c2` so he knows to contact Eve if he sees it again.
2. He decrypts the body with his private key, which only he possesses.
3. He does some math and sends his half of the key exchange back to Eve.

Eve responds to Alice with a `RELAY_EXTENDED` cell containing Bob's response. Now, Alice and Bob are each able to independently complete the Diffie-Hellman key exchange to generate the same private key, `k2`, using information they each shared publicly, along with some other numbers they never disclosed.

Here's a summary of the keys generated so far and who knows what:

| Actor  | `k1` | `k2` |
| ------ | ---- | ---- |
| Alice  | ✅   | ✅   |
| Eve    | ✅   | ❌   |
| Bob    | ❌   | ✅   |

Alice can communicate securely with both Eve and Bob and repeat this as many times as she wants to extend her circuit, forming a long chain of routers.

Remember, any given relay in a Tor circuit can only see the previous hop (who contacted it) and the next hop (whom it should contact). Again, the idea here is to separate the server that knows your identity from the server that knows what was requested. As long as both of these servers don't fall into the wrong hands, it'll be harder for someone to figure out both who you are _and_ what you said.

{% aside %}
Notice I said harder and not _impossible_, because it certainly _is_ possible to de-anonymize Tor users [as we'll learn later](#timing-correlation-attacks-and-raptor).
{% endaside %}

{% details "What's stopping Eve from forging Alice's relay extension request?", true %}
We previously discussed that link-level encryption prevents other network nodes from snooping on Tor cell headers, and that Tor cell encryption prevents other routers in the chain from reading or altering your message as it travels in a circuit. But during the circuit-extension step, what prevents Eve from forging a relay-extend cell, where she sends _her own_ Diffie-Hellman materials to Bob instead of Alice's input? Mainly two things:

1. Alice wouldn't be able to decrypt any response from Bob, since her key would differ from the forged Eve-Bob key.
2. The [Tor encryption algorithm](https://spec.torproject.org/proposals/332-ntor-v3-with-extra-data.html#client-operation-phase-2) has a built-in authentication/verification step, where the client can tell if a response has been forged.
{% enddetails %}

### 3. Communicating on a Tor Circuit

![1. Client sends Guard k1(k2(data)). 2. Guard decrypts outer layer. 3. Guard passes rest along to Exit. 4. Exit decrypts k2(data) to obtain data. 5. Exit replies with k2(response). 6. Guard replies with k1(k2(response)). 7. Client decrypts all layers.](./images/3-relaying-data.png)

So far, Alice:

1. Created a circuit that starts with Eve.
2. Extended the circuit to include Bob on the other end.

Now it's time for Alice to actually ask Bob to do something.

Alice will prepare yet another relay cell (this time, a <dfn>data cell</dfn>) that she'll send to Eve, who will eventually pass it along to Bob, who will finally fulfill Alice's request. Alice will build up this relay data cell like the layers of an onion, starting with the innermost layer intended for Bob's eyes only. Thanks to Tor cell encryption, nobody other than Bob will be able to decrypt the innermost layer because he's the only router who possesses the key `k2`. And thanks to TLS encryption at the link level, no outsider will be able to read cell headers as they travel between relays to try to figure out which circuit they belong to.

First, Alice prepares the "inner" message for Bob by encrypting it with `k2` so that only he can decrypt it:

```
k2("DATA" + metadata + message)
```

Then, Alice encrypts _that_ result with `k1`, forming the outer layer of the onion that only Eve can decrypt:

```
k1(k2("DATA" + metadata + message))
```

Finally, Alice appends this result to a header that includes her previously generated Alice-Eve circuit ID (`c1`) so that Eve knows which of her potentially many keys to use to decrypt the body. The final cell will look something like this:

```
<cell1> = c1 + "RELAY" + k1(k2("DATA" + metadata + message))
```

Alice delivers this doubly encrypted cell to Eve.

When Eve receives Alice's cell, she reads the plaintext header at the start to identify:

1. Which of her circuits with Alice this message corresponds to (`c1`), and
2. What the command is asking her to do (`RELAY`).

Eve uses `c1` to look up her encryption key `k1` in her keychain, which allows her to peel the outermost layer of the "onion". Remember, encrypting the cell with `k1` was the last step that Alice performed, so decrypting it with `k1` is the _first_ step that Eve performs. When Eve decrypts the body, she sees the remaining inner layer of the onion. To her it seems like gibberish, but it is in fact this portion of the body:

```
k2("DATA" + metadata + message)
```

While Eve can't understand what this says because she doesn't have `k2`, she _does_ know where to forward this encrypted data. Recall from the previous section that Eve has an in-memory mapping from Alice's circuit ID `c1` (previous hop) to Bob's circuit ID `c2` (next hop), so she knows to contact Bob since she received a `RELAY` command. Eve now prepares a relay cell for Bob with the following parts:

1. A header with the circuit ID for the next hop (`c2`) and a `RELAY` command.
2. The remaining encrypted portion of the body.

Eve then sends this cell to Bob:

```
<cell2> = c2 + "RELAY" + k2("DATA" + metadata + message)
```

Once he receives the message, Bob uses the circuit ID (`c2`) to look up `k2` in his keychain. He then decrypts the body and does whatever the message instructs. For example, maybe the message tells Bob to return the contents of a website on the clearnet, so Bob would send an HTTP request to the web server for that domain.

On the way back:

1. Bob encrypts his response with `k2` and returns it to Eve, with circuit ID `c2`.
2. Eve encrypts it with `k1` and sends it back to Alice, with circuit ID `c1`.
3. Finally, Alice peels all the layers of the onion to parse Bob's response.

Throughout this entire process, Eve knew who Alice was, but she didn't know what Alice requested because her message was encrypted with the Alice-Bob key. Likewise, Bob didn't know who Alice was, but he did know what was requested.

### Three-Hop Circuits

This particular type of exchange between Alice and Bob is known as a <dfn>two-hop</dfn> circuit since the messages "hop" between two relays:

1. A guard relay (Eve) that receives the initial connection from the client (Alice).
2. An exit relay (Bob) that doesn't know the client but knows what it's requesting.

In a two-hop circuit, the guard relay knows both your identity and the identity of the server that ultimately fulfilled your request. Likewise, the server that fulfills your request knows which server has access to your IP address. If both ends are controlled or observed, a bad actor could de-anonymize you through [timing correlation attacks](https://support.torproject.org/about/attacks-on-onion-routing/) (also known as _traffic confirmation_).

{% quote 'Tor security advisory: "relay early" traffic confirmation attack', "https://blog.torproject.org/tor-security-advisory-relay-early-traffic-confirmation-attack/" %}
A traffic confirmation attack is possible when the attacker controls or observes the relays on both ends of a Tor circuit and then compares traffic timing, volume, or other characteristics to conclude that the two relays are indeed on the same circuit. If the first relay in the circuit (called the "entry guard") knows the IP address of the user, and the last relay in the circuit knows the resource or destination she is accessing, then together they can deanonymize her.
{% endquote %}

What makes a two-hop circuit particularly weak is that if an attacker controls _just one_ of those two relays, they also know which _other_ relay they should target next to observe both ends of a circuit. One way to mitigate (but not completely prevent) these kinds of attacks is to increase the number of hops in a circuit so that the start and end of a circuit are not directly connected to each other. So rather than using just two hops, you might try three, four, five, or more hops. However, increasing the number of relays has some drawbacks beyond a certain point:

1. Each additional hop increases the time the client has to wait for a full response.
2. Controlling just the start and end of a circuit is still enough to de-anonymize you.
3. A bigger circuit could actually compromise security.

The third problem is a matter of probability. Assuming the Tor network has a fixed number of possible relays in its public registry, picking more relays for a circuit just means you're more likely to construct a circuit that includes a compromised relay.

{% details "Why not just introduce an artifical delay?" %}
One idea you might have is to introduce random delays at each relay to thwart timing-based attacks. This would be easy to implement and would solve the timing problem, but it would also make Tor much slower for end users. In turn, this would mean that fewer people would be willing to use Tor in the first place. And the fewer people that use an anonymity network, the less anonymous it becomes. We'll touch on this idea again in [a future section](#strength-in-numbers).
{% enddetails %}

For this reason, Tor typically uses three hops to balance performance and security:

1. A <dfn>guard node</dfn> that sees your IP address and initial request.
2. A <dfn>middle node</dfn> that talks to the guard and exit nodes.
3. An <dfn>exit node</dfn> that fulfills your request.

By increasing the minimum number of hops from two to three, you make it harder to carry out traffic confirmation attacks because the guard node and exit node no longer know about each other, so compromising one doesn't give an attacker information about which guard or exit nodes to target. Thus, an attacker must now rely on probability and controlling a large number of servers or introducing their own malicious nodes somewhere into the network path. At the same time, you haven't increased the circuit size so much that it slows down considerably.

## Onion Services

So far, we've learned how Alice can communicate with Bob without ever revealing her identity. As we saw, Alice does this by picking multiple relay servers and creating a circuit that indirectly connects her to Bob. But what if Bob doesn't want Alice to know his IP address either? Moreover, instead of fetching content from the clearnet on behalf of users, Bob might want to _host_ some content himself within the Tor network itself, in what's collectively referred to as the <dfn>dark web</dfn>. This is where Tor's controversial onion services (formerly known as hidden services) come into play.

{% quote "Hidden services: overview and preliminaries", "https://spec.torproject.org/rend-spec/overview.html" %}
Hidden services aim to provide responder anonymity for bidirectional stream-based communication on the Tor network. Unlike regular Tor connections, where the connection initiator receives anonymity but the responder does not, hidden services attempt to provide bidirectional anonymity.
{% endquote %}

An <dfn>onion service</dfn> is a special kind of Tor server that doesn't publish its IP address in the Tor registry, preventing clients from creating a circuit with it directly like one normally would. Instead, an onion service _reuses the Tor network_ to anonymize itself, creating a two-way circuit with clients. Through multiple steps, a client and onion service will agree to eventually meet somewhere in the middle and both connect to a <dfn>rendezvous point</dfn> (RP): a Tor relay that acts as a shared exit node for two separate Tor circuits, one with the client and another with the hidden service.

![A 6-hop, two-way Tor circuit between a client and an onion service](./images/onion-service.png)

The rendezvous point knows neither the client nor the hidden service, who also don't know each other, and yet they're able to communicate with each other (we'll learn how this works shortly). Notice that this circuit requires six hops in either direction to reach its target rather than the usual three, making it twice as slow.

{% details "A note on the dark web", true %}
Any discussion of the dark web would be incomplete without at least mentioning its reputation. As you can imagine, and as I've already hinted, the dark web isn't just used by privacy-conscious citizens; it's also used by criminals to host illegal content, such as in the infamous case of the [Silk Road marketplace](https://en.wikipedia.org/wiki/Silk_Road_(marketplace)). This is an unintended side effect of anonymity on the web. As I previously mentioned, onion routing was first developed by U.S. military researchers to protect personnel and sensitive intel, not to help criminals. But there's no denying that criminal activity _does_ take place on the dark web, just like it does on the clearnet. Unfortunately, people often treat Tor as being synonymous with the dark web, when that's just one part of it. Fundamentally, using Tor as an overlay is not so different from using a VPN.
{% enddetails %}

### Onion Addresses

Instead of advertising their IP address like normal routers do, onion services identify themselves cryptographically, with a special address of the form `<id>.onion` derived from a public key. Despite seemingly having a domain name, an onion service doesn't _actually_ use the domain name service (DNS); in fact, the `.onion` top-level domain isn't even listed in the [root zone database](https://www.iana.org/domains/root/db), so an ordinary web browser won't be able to perform DNS resolution for these addresses. Rather, each onion service is self-publishing, and addresses of the form `<id>.onion` really only have a meaning within Tor because all Tor clients have agreed on how to interpret and parse these names so they can route data to and from these special servers.

Specifically, an onion address consists of a 32-byte <dfn>onion identity key</dfn>, a 2-byte checksum, and a 1-byte version number; all of those 35 input bytes are encoded in base-32 to produce a human-readable, fixed-length string. Older versions produced 16 characters for address names, but [v3 onion services](https://blog.torproject.org/v3-onion-services-usage/) (the latest at the time of this writing) produce 56-character addresses in base-32. Below is an example:

```
l5satjgud6gucryazcyvyvhuxhr74u6ygigiuyixe3a6ysis67ororad.onion
```

Anyone can host an onion service on the Tor network. In fact, many legitimate companies do this:

- [DuckDuckGo](duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion): `duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion`
- [BBC](https://www.bbc.com/news/technology-50150981): `bbcweb3hytmzhn5d532owbu6oqadra5z3ar726vq5kgwwn6aucdccrad.onion`
- [Internet Archive](https://archive.org/): `archivep75mbjunhxc6x4j5mwjmomyxb573v42baldlqu56ruil2oiad.onion`

{% aside %}
If you host your content both on the internet and as an onion service, you can configure your web server to respond with an [`Onion-Location` HTTP header](https://community.torproject.org/onion-services/advanced/onion-location/) to advertise the service. When a user navigates to your regular site in Tor Browser, they'll see ".onion available" next to the address bar.

![Tor Browser address bar showing an active connection to archive.org, with a purple button to the right of the address bar that reads '.onion available'.](./images/onion-available.png)
{% endaside %}

### How Onion Services Work

So far I've only hinted that there's this vague notion of an anonymous service somewhere in Tor that nobody knows about. But how do you connect to an onion service if you don't even know its IP address? There has to be some way to route a request for an `.onion` address to the corresponding server so the two machines can communicate. And there is! But the explanation is a bit involved, so I'll split it into two parts:

1. First, how an onion service "advertises" itself in Tor.
2. Then, how a client talks to the onion service.

The Tor Project has a great article on this: ["How do Onion Services work?"](https://community.torproject.org/onion-services/overview/)

#### 1. Creating an Onion Service

To register itself as an onion service, a server first generates a long-term public-private key pair (the onion identity keys). These keys will be used in two ways:

- Naming the onion service on the Tor network, and
- Proving the onion service's identity to clients who want to connect to it.

As previously mentioned, an onion service addresses itself in Tor using the format `<id>.onion`, where `<id>` is its identity public key plus some other bytes. Thus, anyone who can see `<id>.onion` can trivially decode the service's public key. This will be important later for verifying that a client is in fact connecting to the right onion service, rather than a man-in-the-middle attacker.

{% aside %}
In this context, "right" just means you're talking to the router that _owns and advertises_ that specific key pair. It makes no assurances about the underlying identity or legitimacy of the service and its human owner.
{% endaside %}

With that preparation out of the way, the onion service:

1. Picks three random routers in the Tor network to act as its <dfn>introduction points</dfn>. An introduction point is a Tor relay that, if it agrees to participate in this process, will in the future accept messages from clients and pass them along to the underlying onion service.
2. Creates a Tor circuit with each introduction point.

![Onion service creates three separate Tor circuits with three randomly selected introduction points.](./images/introduction-points.png)

3. Generates a message called a <dfn>descriptor</dfn> that consists of its public key plus the addresses of the introduction points. The onion service signs this descriptor with its private key. That way, anyone who has the address for this service can later use its public key to verify the signature; when clients do this, they will find both the public key and the addresses of the introduction points. If the signature doesn't match, then the descriptor can't belong to this `<id>.onion` address.
4. Publishes the descriptor to special Tor relays called <dfn>[Hidden Service Directories](https://spec.torproject.org/rend-spec/deriving-keys.html)</dfn> (HSDirs). An HSDir maps one or more `.onion` addresses to their corresponding signed descriptors. These servers rotate on a time-based [hash ring](https://spec.torproject.org/rend-spec/deriving-keys.html#WHERE-HSDESC) to mitigate denial-of-service attacks.


{% aside %}
When creating a Tor circuit with its selected introduction points, an onion service technically _does_ expose its IP address to each guard node that it initially connects to. However, the key detail is that those guard nodes don't know that they're talking to an onion service because an onion service appears to be any ordinary client, and it doesn't send the guard node anything other than a create cell to start a circuit. Remember, each router in Tor only knows who contacted it and whom it should contact next. Only the introduction points on the other end of these circuits will know that they're speaking to an onion service, but they won't know its IP address. Thus, an onion service is anonymous.
{% endaside %}

#### 2. Connecting to an Onion Service

First, the client chooses a service it wants to connect to and enters its `.onion` address into their Tor client software (e.g., Tor Browser). You can find a list of these services in the software itself, or you may already know the address of a service because it was listed somewhere on the internet or someone shared it with you. Either way, here's what happens next at a high level:

{% aside %}
For brevity and prettier formatting, I'm using "HS" as an abbreviation for hidden service and "RP" for rendezvous point.
{% endaside %}

1. Client looks up the address of the HSDir that has the requested HS's descriptor.
2. Client creates a Tor circuit with the HSDir to obtain the HS descriptor.
3. Using the HS's known public key, client checks the descriptor signature.

If the signature doesn't match, the client aborts. Otherwise:

1. Client chooses a random Tor relay to serve as a <dfn>rendezvous point</dfn> (RP).
2. Client creates a Tor circuit with RP and sends it a temporary password.
3. RP accepts the connection and waits for a second connection with the password.
4. Client creates a separate circuit with one of the three introduction points.
5. Client encrypts the temporary password and RP address with the HS's public key and relays this cell to the introduction point along with an `INTRODUCE` command.
6. Introduction point forwards this cell to the HS via their previous long-term circuit.
7. HS decrypts the cell with its private key and finds the password and RP address.
8. HS creates a Tor circuit with RP and sends a cell containing the same password.
9. Client and HS can now communicate via Tor circuits on both ends of the RP.

{% aside %}
Keep in mind that throughout this entire process, link encryption is still used to prevent outsiders from decrypting Tor cells in transit.
{% endaside %}

## The Limitations of Tor

We've spent a lot of time discussing how Tor works, but the unfortunate reality is that Tor only anonymizes you if you can trust that it hasn't been compromised. As we'll see in the next few sections, anonymity networks like Tor aren't _perfect_, and [they don't claim to be](https://support.torproject.org/faq/staying-anonymous/):

{% quote "Am I totally anonymous if I use Tor Browser?", "https://support.torproject.org/faq/staying-anonymous/" %}
Tor Browser includes many privacy protections, but it cannot guarantee perfect anonymity. Follow these best practices to reduce risks and stay safer online.
{% endquote %}

### Timing Correlation Attacks and RAPTOR

I mentioned a few times in this article that an attacker would need direct access to both ends of a circuit to de-anonymize or correlate your traffic, which in turn requires control over a large number of Tor nodes. But not only has that already happened, it's also not the only option.

Sure, in some cases, government agencies _have_ successfully de-anonymized Tor traffic by directly controlling Tor nodes, such as by raiding operators:

- ["NSA and GCHQ target Tor network that protects anonymity of web users"](https://www.theguardian.com/world/2013/oct/04/nsa-gchq-attack-tor-network-encryption)
- ["Tor anonymity compromised by law enforcement. Is it still safe to use?"](https://www.malwarebytes.com/blog/news/2024/09/tor-anonymity-compromised-by-law-enforcement-is-it-still-safe-to-use)
- ["Operation Onymous"](https://en.wikipedia.org/wiki/Operation_Onymous)

But you don't actually need direct access to Tor nodes; you just need a way to _observe_ the traffic going into and out of them to match up the timing of inbound and outbound requests. This requires a massive amount of network bandwidth and storage, which intelligence agencies just happen to have.

{% quote '"RAPTOR: Routing Attacks on Privacy in Tor"', "https://www.princeton.edu/~pmittal/publications/raptor-USENIX15.pdf" %}
There are essentially two ways for an adversary to gain visibility into Tor traffic, either by compromising (or owning enough) Tor relays or by manipulating the underlying network communications so as to put herself on the forwarding path for Tor traffic.
{% endquote %}

To understand how this is possible, we first need to know how internet routing works. The Internet relies on the [Border Gateway Protocol (BGP)](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) to route packets between Autonomous Systems (networks of networks), from a source IP to its destination. It would be infeasible for your ISP to directly relay your packets from your home network all the way to an external server halfway across the world. Instead, it forwards your request to an intermediate node, and that node forwards it to the next closest node, and so on, while trying to pick the shortest and most optimal path based on [routing tables](https://en.wikipedia.org/wiki/Routing_table). This frees up your ISP's nodes to serve more requests at any given point in time. By analogy, this is a bit like if a restaurant partners with a third-party delivery service rather than asking its own employees to make deliveries.

Unfortunately, BGP has no built-in authentication to verify that an autonomous system actually owns the range of IP addresses that it announces, which makes this protocol vulnerable to man-in-the-middle (MITM) and impersonation attacks. In a traditional MITM attack, a bad actor might impersonate a legitimate server to try to route you somewhere else and steal your data. On the web, this is usually flagged by TLS because the fake server doesn't have the real server's private key, so it fails the cryptographic challenge and your browser displays a warning. But what if a bad actor is smarter than that? Maybe instead of _redirecting_ your request, they quietly _log_ it for future analysis before forwarding your request to its intended recipient like nothing ever happened. This can allow them to carry out timing correlation attacks on anonymity networks by disguising themselves as legitimate network nodes.

Imagine a scenario where an attacker is able to trick your ISP into relaying your outbound packets to a malicious node somewhere along the routing path that logs all traffic passing through it. Maybe the node does this by advertising fast speeds or by claiming to own a certain range of IP addresses (even if it doesn't!). When you try to connect to a Tor guard node, your network packets might first pass through this "observer" node before reaching the guard. Sure, the message itself would still be encrypted with keys that the observer node doesn't have (TLS and Tor), but your IP address is always unencrypted and visible as part of your request to the guard node, and the IP addresses of web servers are not encrypted when exit nodes try to request content on your behalf on the other end. All that matters is the _timing_ of these requests, not their contents. Because exit relays also use BGP to contact web servers, a successful attacker could observe a large amount of inbound and outbound Tor traffic if they position themselves in that routing path at the right place. Some of that traffic would identify users connecting to guard nodes, and some of it would identify which servers are being contacted by exit nodes, and the timing of both could be used to de-anonymize you.

{% aside %}
An analogous concept in the real world is [StingRay tracking](https://en.wikipedia.org/wiki/Stingray_use_in_United_States_law_enforcement), where law enforcement use a special device that tricks nearby phones into thinking they're connecting to a legitimate phone tower, when in fact the device is intercepting and logging all communication your phone sends out.
{% endaside %}

Recall that Tor was designed to be a low-latency network, so it doesn't introduce any artificial delays since that would frustrate users into leaving, which in turn would weaken its anonymity. But that also makes it inherently susceptible to these kinds of traffic correlation attacks since circuit latencies are somewhat predictable.

{% aside %}
**Note**: Some ISPs have begun to implement cryptographic signing for BGP to protect against these kinds of attacks since they affect not only Tor but _all_ internet traffic. Cloudflare is tracking the progress of BGP signing by network operators here: isbgpsafeyet.com.
{% endaside %}

#### Rotating Circuits

One way Tor tries to make it harder to correlate traffic is by picking new middle and exit nodes for your circuit every few minutes, which you can see in real time if you click the circuit button in Tor Browser. The goal is to prevent long-lived connections since it's easier to de-anonymize you with timing correlation if an observer has lots of traffic data from a single Guard-Exit pair; if the exit node constantly changes, an observer now has to work harder to figure out which exit nodes are serving your requests.

<figure>
  <img src="./images/tor-circuit-refresh.png" alt="Inspecting a circuit in Tor Browser shows three nodes: Norway (guard), Germany (middle), Austria (exit). The middle and exit nodes will change periodically, or you can do it manually. But the guard node never changes." />
  <figcaption>Tor Browser circuit details. Note in particular the button that lets you manually generate a new circuit, as well as the disclaimer that the guard node may not change.</figcaption>
</figure>

For instance, if you're browsing `example.com` on the circuit `G->M->E`, the Tor client software will randomly pick new middle and exit nodes to connect to after some time and abandon the old connections, while keeping the guard node fixed (usually). Any new HTTP requests you send to the web server will be forwarded along those new connections to the new exit node. Tor doesn't always rotate the guard node, though, because that would increase the likelihood that you will eventually connect to one that is either directly owned by an adversary or along an observed network path. (Of course, there's no guarantee that the original guard node you connected to wasn't _already_ being observed, but that is much less likely than if you were to repeatedly rotate the guard node.)

### Strength in Numbers

Anonymity networks like Tor are only effective if enough people use and trust them, allowing any given user to blend into the crowd, so to speak. But at the same time, there's no widespread adoption of Tor because it's obscure and confusing for ordinary folks, who tend to associate Tor with criminal activity because of how it's portrayed in popular culture. For example, you'll regularly see sponsored ads for VPNs on YouTube videos, but nobody ever talks about Tor.

Tor publishes its [user counts](https://metrics.torproject.org/userstats-relay-table.html) on a regular basis, and the numbers show just how underused it really is. Here are the top ten countries for the three-month period from `2026-03-12` to `2026-06-10`:

<table>
  <caption>Tor user counts, March 2026 to June 2026. <a href="https://metrics.torproject.org/userstats-relay-table.html">Source: Tor Project user metrics</a>.</caption>
  <thead>
    <tr>
      <th scope="col">Country</th>
      <th scope="col" class="numeric">User Count</th>
      <th scope="col" class="numeric">Percent</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>United States</td>
      <td class="numeric">639866</td>
      <td class="numeric">16.07%</td>
    </tr>
    <tr>
      <td>Germany</td>
      <td class="numeric">332186</td>
      <td class="numeric">8.34%</td>
    </tr>
    <tr>
      <td>Brazil</td>
      <td class="numeric">183654</td>
      <td class="numeric">4.61%</td>
    </tr>
    <tr>
      <td>India</td>
      <td class="numeric">162132</td>
      <td class="numeric">4.07%</td>
    </tr>
    <tr>
      <td>France</td>
      <td class="numeric">133386</td>
      <td class="numeric">3.35%</td>
    </tr>
    <tr>
      <td>Indonesia</td>
      <td class="numeric">126903</td>
      <td class="numeric">3.19%</td>
    </tr>
    <tr>
      <td>Netherlands</td>
      <td class="numeric">120711</td>
      <td class="numeric">3.03%</td>
    </tr>
    <tr>
      <td>Spain</td>
      <td class="numeric">105555</td>
      <td class="numeric">2.65%</td>
    </tr>
    <tr>
      <td>Ukraine</td>
      <td class="numeric">97812</td>
      <td class="numeric">2.46%</td>
    </tr>
    <tr>
      <td>Finland</td>
      <td class="numeric">95153</td>
      <td class="numeric">2.39%</td>
    </tr>
  </tbody>
</table>

According to this data, there were roughly 3.9 million total users over that three-month period, which is a miniscule 0.05% (yes, _0.05%_, not 5%!) of the world population (~8.3 billion as of the end date for that period). Within the U.S. alone, only 0.19% of ~349 million Americans used Tor in that time period.

Remember, your ISP can still see that you _connected_ to a Tor node since these servers have [known public IP addresses](https://consensus-health.torproject.org/consensus-health.html) (unless you first connect to a VPN or a [bridge relay](https://support.torproject.org/relays/getting-started/what-is-a-bridge/) before connecting to Tor). In fact, many web servers block requests originating from Tor exit nodes and even VPN nodes. Even if people can't read the contents of the messages you pass to Tor, the mere fact that you connected to the network could be enough to trace a request back to you if there are very few (if any) other Tor users in your geographic area. For example, in 2013 the FBI was able to identify [a Harvard student who used Tor to make a bomb threat](https://www.schneier.com/blog/archives/2013/12/tor_user_identi.html); they did this by requesting a list of all students who had recently connected to Tor nodes on campus.

### Other Methods of De-Anonymization

{% quote "Gwern - Death Note: L, Anonymity & Eluding Entropy", "https://gwern.net/death-note-anonymity#de-anonymization" %}
Computer security research offers more scary results. Perhaps because “everything is correlated”, there are an amazing number of ways to break someone’s privacy and de-anonymize them.
{% endquote %}

Users can also compromise their own anonymity in ways that Tor can't prevent:

1. If you previously signed up for an account on a website outside of Tor, and then you log into your account via Tor, it doesn't matter how many relay servers sit between you and the exit node: The web server on the other end already logged your IP address before and knows who you are.
2. If you download or install software via Tor, and those apps make requests to external servers as part of the installation process or while running on your machine, your IP address will again be exposed because the request originates from your home network, not from a Tor exit node.

Taking things a step further, websites can still uniquely identify your particular device with <dfn>fingerprinting</dfn>, where they collect and combine a bunch of data points (either client side or server side) about your device:

- All HTTP request headers you sent.
- Whether you have GPU acceleration enabled.
- What fonts you have installed, based on whether they load when requested.
- Your device resolution, DPI, refresh rate, color depth, etc.
- [`AudioContext` fingerprinting](https://fingerprint.com/blog/audio-fingerprinting/).
- And much more.

When combined, these and other data points can be used to track your device on the web without necessarily identifying _who_ it belongs to or where it's located.

{% aside %}
Tor Browser does have [some built-in protections against fingerprinting](https://support.torproject.org/tor-browser/features/fingerprinting-protections/), such as blocking WebGL, spoofing user-agent headers, or resizing the browser frame. Effectively, this distills the wider pool of unique device fingerprints into "buckets" of similar fingerprints, making it harder to uniquely identify your particular device.
{% endaside %}

### Harvest Now, Decrypt Later

Much of cryptography relies on algorithms like Diffie-Hellman to exchange keys publicly in such a way that makes it prohibitively difficult to compute the same private keys on current hardware by brute force. The only reason this works is because computers are currently not fast enough to decrypt these keys. Even if all the computers in the world were to band together to parallelize this task, it would take several orders of magnitude of the _lifetime of our universe_ to finish.

But with advances in computing, it's possible that government agencies may one day be able to decrypt internet traffic by brute force, and it's unlikely they would ever disclose that they have this capability. Even if Tor and the rest of the internet were to adopt [quantum- or AI-resistant encryption algorithms](https://www.nist.gov/news-events/news/2022/07/nist-announces-first-four-quantum-resistant-cryptographic-algorithms) going forward, this wouldn't retroactively strengthen weakly encrypted messages from the past. Someone could simply decide to play the long game: log all encrypted packets for now, and wait until newer hardware allows them to go back and decrypt older messages that were encrypted with weaker algorithms. This strategy is known as <dfn>[harvest now, decrypt later](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later)</dfn>.

{% aside %}
In fact, as I was editing this article in November 2026, unconfirmed rumors began floating around that AI may have found a vulnerability in RSA encryption. Cloudflare's CEO [claimed to have been briefed on a security incident](https://x.com/eastdakota/status/2128329678633287903) related to this, and at the same time the NSA [advised agencies to immediately migrate to quantum-resistant encryption](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). Nothing concrete was confirmed, but it was a good wake-up call and a reminder to folks that no method of encryption is fully future proof.
{% endaside %}

## Summary

As we learned, Tor is a decentralized protocol that helps you browse the web anonymously by forwarding your request to multiple servers, isolating the first server that knows who you are from the final server that knows what's being requested. Extending this idea, Tor nodes themselves can reuse the network to create hidden services that host content, with bidirectional anonymity. But at the end of the day, Tor can't _guarantee_ perfect anonymity, and certain types of attacks can allow outsiders to observe and de-anonymize Tor traffic.

## References and Further Reading

- ["Tor: The Second-Generation Onion Router"](https://svn-archive.torproject.org/svn/projects/design-paper/tor-design.pdf)
- [Tor Specifications: "A short introduction to Tor"](https://spec.torproject.org/intro/index.html)
- [Tor Project: "Onion Services"](https://tb-manual.torproject.org/onion-services/)
- [Tor Project: "How do Onion Services work?"](https://community.torproject.org/onion-services/overview/)
- [Tor Specifications: "The introduction protocol"](https://spec.torproject.org/rend-spec/introduction-protocol.html)
- [Computerphile: "TOR Hidden Services"](https://www.youtube.com/watch?v=lVcbq_a5N9I)
- [RAPTOR: Routing Attacks on Privacy in Tor](https://www.princeton.edu/~pmittal/publications/raptor-USENIX15.pdf)
