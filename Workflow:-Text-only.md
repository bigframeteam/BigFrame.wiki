### Query

Aggregate sentiment scores over all available tweets for each of the specified products.

### Pictorial workflow

![alt-text](TextWorkflow.png)

### Description

* In the first step, every tweet is parsed and the tweets that don't mention any of the specified products are filtered out. One thing to note is that in our present implementation, no text analysis is done to extract which product a tweet is talking about and instead we get this mapping from a metadata property associated with a tweet.
* Sentiment analysis is run on all the relevant tweets. Any script packaged in a jar can be used to do this analysis. We provide a naive sentiment extractor by default.
* Finally, sentiment scores are aggregated to get total sentiment on each of the specified products.

### Scala script for Spark

```
   def addSentimentScore(tweets: RDD[(Tweet)]): RDD[(Tweet)] = {
       val extractor = new NaiveSentimentExtractor()
       return tweets.map( t => new Tweet(t.text, t.created_at, t.user, 
           try{ extractor.extract(t.text).toDouble } catch { case e: Exception => 0.0 }))
   }
   
   // parse all tweet JSon objects
   val tweetFile = sc.textFile(path)
   val tweetsRDD = tweetFile.map(line => parse[Tweet](line))
   // filter out tweets not talking about specified products
   val selected = productStart until productEnd
   val filteredTweets = allTweets filter (t => (selected contains t.product_id.toInt))
   // extract sentiment for all filtered tweets
   val scoredTweets = addSentimentScore(filteredTweets) map (
	       t => (t.product_id, (t.created_at, t.sentiment)))
   // sum up the sentiment scores for each product
   val report = scoredTweets.reduceByKey((a, b) => (a._1, a._2 + b._2)).mapValues(t => t._2)
   // save the result
   report.saveAsTextFile(output_path)
```
Note: 'productStart' and 'productEnd' are selectivity parameters.