[Freebase](http://www.freebase.com) and [Wikidata](http://wikidata.org) are independently developed. For data integration, the consolidation of the homogeneous entities is important since it ensures the integrity and consistency of data. To identify and connect same entities between two data sources, we extract a set of same entities between Freebase (2015-02-10) and Wikidata (2015-02-07) via their own [Wikipedia](http://wikipedia.org) reference link (i.e. wiki-keys of Freebase and Wikipedia URLs of Wikidata).

The statistics of Freebase and Wikidata are described in the following:

|          	| Version    	| Wikipedia article links 	|
|----------	|------------	|-------------------------	|
| Freebase 	| 2015-02-10 	|      4,446,380 entities 	|
| Wikidata 	| 2015-02-07 	|     15,403,618 entities 	|

SameAs extraction results based on Max Confidence approach:

|	          | Mapping Pairs	| Freebase Entities	        | WikiData Entities    |
|----------	  |------------	        |-------------------------	|---------------       |   
| Max Confidence  |4,395,258	        | 4,393,026	                | 4,395,171            | 

Max Confidence Approach generated 4,395,258 sameAs relations, where Freebase entities are of 4,393,026, and WikiData entities are of 4,395,171.
The composition of sameAs relations based on Max Confidence is analyzed as follows:

|	                                 | Max Confidence	         | Ratio    |
|--------------------------------------  |--------------------           |-------   | 
|1 Freebase – 1 Wikidata	         |4,390,685	                 | 99.8960% |
|1 Freebase – Multiple Wikidata	         |4,400                	         | 0.1001%  | 
|Multiple Freebase – 1 Wikidata	         |143	                         | 0.0033%  |
|Multiple Freebase – Multiple Wikidata	 |30	                         | 0.0006%  |
|Total	                                 |4,395,258	                 | 100%     |
