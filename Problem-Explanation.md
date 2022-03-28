# Problem Statement
## Ransomware attacks
Starting as early as 1989 with the first documented ransomware known as the AIDS trojan, the use of ransomware scams has grown internationally. Governments worldwide saw a 1,885% increase in ransomware attacks, and the health care industry faced a 755% increase in those attacks in 2021.

A ransomware attack is a virus that infects a computer, a server or a storage device, by temporarily corrupting all of its files with a special encryption. The key to unlock this encryption is only available with the attacker. In exchange for this key, the attacker demands a certain amount of ransom, this is where the attack name derives from.

Over the past four years, the ransom demanded by hackers increased by a shocking 2,966.66 percent. In 2021, the average ransom demand reached $ 220,298 — up 43 percent compared to 2020. The explosive growth in ransomware demand was in 2019, where the average ransom demand grew 14 times, up from $ 6,000 in 2018 to $ 84,000 by the end of the year.

## Ransom and Bitcoin ₿
These payments usually take several forms to be executed. For instance, ransomware attackers usually demand payment to be wired through Western Union or paid through a specialized text message. Some attackers demand payment in the form of gift cards like an Amazon or iTunes Gift Card. Recently, the attackers started asking the victims to purchase the bitcoins required to pay the ransom. The victim sends the money via a bitcoin exchange to the hacker's bitcoin wallet. The criminals confirm payment via email or a Tor site and, if the victim is lucky, will provide the means to decrypt the victim's files. The attackers took advantage of the anonymity provided by the different cryptocurrencies such as Bitcoin, Ethereum or Dogecoin. Even though all transactions are public by nature, user identification is not required to join the network.

People were and still are paying these ransoms due to the importance of their encrypted data. These numbers are even increasing over the years. Especially that the proportion of Cryptolocker (a ransomware) victims claim to have agreed to pay the ransom to recover their files (41%) seems to be much larger than expected (3% was conjectured by Symantec, 0.4% by Dell SecureWorks).

## Taking action
Many studies were conducted in order to tackle this problem and try to reduce its effects on users of the world wide web. The majority of these studies were based on pre-set filtering and pre-defined rules to decide whether a party is an attacker or not.The goal was to track the different ransomware attack families in order to limit their actions and proceed to label them as malicious.

In this challenge, the goal will be to create a model that is able to detect whether the given addresses belong to any of the attacker families by tracing the cryptocurrency transactions in the entire Bitcoin transaction graph from 2009 to 2018.

# Extracted Features
We extract from the graph of Bitcoin transactions a number of features that are resampled on a 24-hour frame.

Using the graph topology, we define the following features:

- income
- neighbors
- weight
- length
- count
- loop

Let's explain how we get each feature and what do they mean. In order to do so, we must at first define the directed graph G = (V, E), where:

V are the vertices that represent a user, in our case each user is represented by an address e.g. the hash of the user's nickname
E are the edges that represent a part of a transaction, originating from an output address  and is directed towards an input address .
N.B.: We note that a full transaction can contain more than one input address , i.e. it can be formed of more than one edge originating from the same or from different output addresses .

This structure of G is called an address-transaction structure, which represents all the transactions done between all the different users in the blockchain, in our case Bitcoin, between 2009 January and 2018 December.

Hence, we define the income of an address  as the total amount of coins output to , i.e. the sum of all the edges that have an input address  equal to .

Also, we denote the neighbors of an address  the number of transactions which have  as one of its output addresses , i.e. the number of distinct addresses that u has sent money towards.

While the first two features were cumulative i.e. they can grow over time in the graph, the remaining features are extracted from the graph basing on the specific 24-hour interval.

To better understand how we extract these features from the graph, we need to introduce the concept of a starter transaction.

We consider a window  of 24 hours interval, where we have a number of transactions that happen in each hour of this window . We mark the timestamp of the earliest transaction done in this window as . We define the set of all the output transactions that are originated before the timestamp  as . In this case, we can name a transaction as a starter transaction if it does not contain any output transaction from the set . In other terms, the transaction does not contain an output transaction originating from the current window .

To clarify the image, we give the following example of a window  that contains more than one starter and non-starter transactions:


Here, we have a toy network of 10 users (addresses) and 7 full transactions. The transactions tx1, tx3, tx4, and tx5 are starter transactions, whereas the other transactions are not. We notice the coin amounts that are shown on the edges, and that the sum of the input transactions is equal to the sum of the output transactions.

Now, we can continue defining the extracted features:

<center><img src="https://github.com/Bourhano/BitcoinRansomewareDetection/raw/master/media/graph_transactions.jpg" width="500"/></center>

We denote weight of an address  the sum of fraction of coins that originate from a starter transaction and reach .

We also define the loop of an address  which is the number of starter transactions which are connected to  with more than one directed paths, e.g. in our toy network, the address  has the loop equal to 1; this is because of the starter transaction tx4 that splits its coins, moves these coins in different paths, and then merge these coins in the same address .

For the length and count features, we define a chain ending at  as an acyclic directed path originating from any starter transaction and ending at address .

So, the length of an address  is the number of non-starter transactions on its longest chain. A length of zero implies that the address is an output address of a starter transaction.

Finally, the count of an address  is the number of starter transactions which are connected to u through a chain.