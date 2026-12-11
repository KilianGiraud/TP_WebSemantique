
> Étudiant : Kilian GIRAUD
> Promotion : M2 Informatique GLIA
> Module : Web Sémantique

---
# 1. Linked Open Data
## Question 1 

**Question 1 -** Se rendre sur [la documentation de l’API de recherche du Knowledge Graph](https://developers.google.com/knowledge-graph) et prendre connaissance de cette première page


J'ai ouvert, j'ai vu, j'ai pas vaincu

## Question 2

**Question 2 -** Quel standard est utilisé pour structurer la connaissance dans le Know- ledge Graph ?


Les standards utilisés sont les types **schema.org**.

## Question 3

**Question 3 -** Se rendre sur [la page de test de l’API et rechercher « hugo »]([[TP_LOD.pdf#page=1&annotation=27R|TP_LOD, page 1]])


```json
{
  "@context": {
    "resultScore": "goog:resultScore",
    "EntitySearchResult": "goog:EntitySearchResult",
    "detailedDescription": "goog:detailedDescription",
    "@vocab": "http://schema.org/",
    "goog": "http://schema.googleapis.com/",
    "kg": "http://g.co/kg"
  },
  "@type": "ItemList",
  "itemListElement": [
    {
      "resultScore": 1056.423461914062,
      "result": {
        "name": "Hugo Motta",
        "description": "President of the Chamber of Deputies of Brazil",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Motta",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Motta Wanderley da Nóbrega is a Brazilian physician and politician, affiliated with the Republicans. He is a federal deputy for the state of Paraíba, and is the current President of the Chamber of Deputies."
        },
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/g/12323zkh_"
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 756.3018798828125,
      "result": {
        "@type": [
          "Corporation",
          "Thing",
          ""
        ],
        "name": "Hugo Boss",
        "description": "Fashion company",
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Boss AG is a German designer fashion company headquartered in Metzingen, Baden-Württemberg, Germany. The company sells clothing, accessories, footwear, and leather goods. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_Boss"
        },
        "url": "http://www.hugoboss.com/",
        "@id": "kg:/m/025rywz"
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 574.03558349609375,
      "@type": "EntitySearchResult",
      "result": {
        "name": "Hugo",
        "@id": "kg:/g/11bz0zv6h4",
        "@type": [
          "Thing",
          "SoftwareApplication"
        ],
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo is a static site generator written in Go. Steve Francia originally created Hugo as an open source project in 2013. Since v0.14 in 2015, Hugo has continued development under the lead of Bjørn Erik Pedersen with other contributors. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_(software)"
        }
      }
    },
    {
      "result": {
        "@type": [
          "Thing",
          "Person"
        ],
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Weaving",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Wallace Weaving is a stage, screen, and voice actor. Born in Colonial Nigeria to British parents, Weaving has lived in Australia since 1976, although he retains British citizenship. He undertook his acting training at NIDA in Sydney. "
        },
        "description": "Stage actor",
        "@id": "kg:/m/016ypb",
        "name": "Hugo Weaving"
      },
      "resultScore": 328.28436279296881,
      "@type": "EntitySearchResult"
    },
    {
      "result": {
        "detailedDescription": {
          "articleBody": "Hugo Timothée Ekitike is a French professional footballer who plays as a striker for Premier League club Liverpool and the France national team.\n",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_Ekitike"
        },
        "@id": "kg:/g/11hzxfmjsh",
        "name": "Hugo Ekitike",
        "description": "French footballer",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult",
      "resultScore": 325.4229736328125
    },
    {
      "resultScore": 291.3173828125,
      "@type": "EntitySearchResult",
      "result": {
        "name": "Hugo TSR",
        "@type": [
          "Person",
          "Thing"
        ],
        "description": "Rap music artist",
        "@id": "kg:/m/012rmztm"
      }
    },
    {
      "result": {
        "@id": "kg:/m/01vh096",
        "detailedDescription": {
          "articleBody": "Victor-Marie Hugo, vicomte Hugo was a French Romantic author, poet, essayist, playwright, journalist, human rights activist and politician. He is one of the most revered French writers in history.\nHis most famous works are the novels The Hunchback of Notre-Dame and Les Misérables. In France, Hugo is known for his poetry collections, such as Les Contemplations and La Légende des siècles. Hugo was at the forefront of the Romantic literary movement with his play Cromwell and drama Hernani. ",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Victor_Hugo"
        },
        "@type": [
          "Person",
          "Thing"
        ],
        "description": "Author and former Deputy of the French National Assembly",
        "name": "Victor Hugo"
      },
      "@type": "EntitySearchResult",
      "resultScore": 253.32490539550781
    },
    {
      "resultScore": 238.18017578125,
      "@type": "EntitySearchResult",
      "result": {
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Rafael Chávez Frías was a Venezuelan politician, revolutionary, and military officer who was the president of Venezuela from 1999 until his death in 2013. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_Ch%C3%A1vez"
        },
        "description": "Venezuelan Politician",
        "name": "Hugo Chávez",
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/m/0d1b_"
      }
    },
    {
      "resultScore": 237.29359436035159,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Thing",
          "Person"
        ],
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_Camberos",
          "articleBody": "Hugo Camberos Figueroa is a Mexican professional footballer who plays as a winger for Liga MX club Guadalajara and the Mexico national team."
        },
        "name": "Hugo Camberos",
        "description": "Mexican footballer",
        "@id": "kg:/g/11sx6xll6x"
      }
    },
    {
      "resultScore": 224.12693786621091,
      "result": {
        "description": "American singer-songwriter and YouTuber",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Rebecca_Black",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Rebecca Renee Black is an American singer, songwriter and YouTuber. She gained extensive media coverage when the music video for her 2011 debut single \"Friday\" went viral on YouTube and various social media sites. "
        },
        "@id": "kg:/m/0gjd8f0",
        "@type": [
          "Thing",
          "Person"
        ],
        "name": "Rebecca Black"
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 217.85003662109381,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Thing"
        ],
        "name": "Hugo",
        "@id": "kg:/g/11dyl7wqd",
        "description": "Movie character"
      }
    },
    {
      "result": {
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Joe_Lycett",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Joe Lycett is a British comedian, television presenter, consumer rights advocate and artist. He has appeared on many TV shows, including Live at the Apollo, Taskmaster, Never Mind the Buzzcocks, 8 Out of 10 Cats, QI, as the announcer on Saturday BBC One show Epic Win, the narrator for Ibiza Weekender and as the presenter on BBC Two's The Great British Sewing Bee, and Channel 4's Joe Lycett's Got Your Back and Travel Man. "
        },
        "description": "British comedian and TV show host",
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/m/0h3wxws",
        "name": "Joe Lycett"
      },
      "resultScore": 196.48301696777341,
      "@type": "EntitySearchResult"
    },
    {
      "result": {
        "@type": [
          "MusicGroup",
          "Thing"
        ],
        "name": "Hugo &amp; Guilherme",
        "description": "Musical group",
        "@id": "kg:/g/11h5vd5h_c"
      },
      "@type": "EntitySearchResult",
      "resultScore": 185.68675231933591
    },
    {
      "resultScore": 173.40907287597659,
      "result": {
        "description": "Belgian footballer",
        "@id": "kg:/g/11c3ywb0fx",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Cuypers",
          "articleBody": "Hugo Cuypers is a Belgian professional footballer who plays as a striker for Liga MX club Monterrey and the Belgium national team.",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "name": "Hugo Cuypers",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "result": {
        "name": "Hugo Salazar",
        "@type": [
          "Person",
          "Thing"
        ],
        "description": "Spanish singer",
        "@id": "kg:/m/0nhc5pn"
      },
      "resultScore": 171.74786376953119,
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 170.283935546875,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Person",
          "Thing"
        ],
        "name": "Hugo González",
        "description": "Boston Celtics guard",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Gonz%C3%A1lez_(basketball)",
          "articleBody": "Hugo González Peña is a Spanish professional basketball player for the Boston Celtics of the National Basketball Association.",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "@id": "kg:/g/11s90y03fj"
      }
    },
    {
      "resultScore": 168.36003112792969,
      "result": {
        "@id": "kg:/m/027wjbx",
        "description": "French footballer",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Lloris",
          "articleBody": "Hugo Hadrien Dominique Lloris is a French professional footballer who plays as a goalkeeper for Major League Soccer club Los Angeles FC. He is one of the few players who have amassed over 1,000 career appearances.\n",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "name": "Hugo Lloris",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "@type": "EntitySearchResult",
      "result": {
        "description": "American record producer",
        "name": "Chad Hugo",
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/m/04vrxh",
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Charles Edward Hugo is an American record producer. He was one half of the production duo the Neptunes, which he formed alongside Pharrell Williams in 1992. ",
          "url": "https://en.wikipedia.org/wiki/Chad_Hugo"
        }
      },
      "resultScore": 166.44343566894531
    },
    {
      "resultScore": 161.2432556152344,
      "result": {
        "name": "Chulachak Chakrabongse",
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/m/0glqc0x",
        "detailedDescription": {
          "articleBody": "Hugo Chakrabongse Levy, known under the mononym Hugo or Thai name Chulachak Chakrabongse is a British Thai actor and singer-songwriter. ",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_(musician)"
        },
        "description": "Thai actor"
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 158.82000732421881,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "TVSeries",
          "Thing"
        ],
        "name": "Hugo",
        "@id": "kg:/g/1hc0h3y5h",
        "description": "TV series"
      }
    }
  ]
}
```
## Question 4

**Question 4 -** Notez les différents types de ressources qui sont retournés par l'API


Les différents types sont : 

- EntitySearchResult
- ItemList
- Person
- Thing
- Corporation
- Organization
- SoftwareApplication
- MusicGroup
- TVSeries

## Question 5

**Question 5 -** Effectuez la même recherche mais en ne filtrant que sur les ressources qui sont des personnes


```json
{
  "@context": {
    "goog": "http://schema.googleapis.com/",
    "kg": "http://g.co/kg",
    "EntitySearchResult": "goog:EntitySearchResult",
    "resultScore": "goog:resultScore",
    "detailedDescription": "goog:detailedDescription",
    "@vocab": "http://schema.org/"
  },
  "@type": "ItemList",
  "itemListElement": [
    {
      "resultScore": 1056.423461914062,
      "result": {
        "@id": "kg:/g/12323zkh_",
        "@type": [
          "Person",
          "Thing"
        ],
        "name": "Hugo Motta",
        "description": "President of the Chamber of Deputies of Brazil",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Motta",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Motta Wanderley da Nóbrega is a Brazilian physician and politician, affiliated with the Republicans. He is a federal deputy for the state of Paraíba, and is the current President of the Chamber of Deputies."
        }
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 435.37857055664062,
      "result": {
        "name": "HUGO",
        "@id": "kg:/g/11sw0c_578",
        "description": "Musical artist",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 328.28436279296881,
      "result": {
        "@id": "kg:/m/016ypb",
        "name": "Hugo Weaving",
        "detailedDescription": {
          "articleBody": "Hugo Wallace Weaving is a stage, screen, and voice actor. Born in Colonial Nigeria to British parents, Weaving has lived in Australia since 1976, although he retains British citizenship. He undertook his acting training at NIDA in Sydney. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_Weaving",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "description": "Stage actor",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 325.4229736328125,
      "result": {
        "@id": "kg:/g/11hzxfmjsh",
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_Ekitike",
          "articleBody": "Hugo Timothée Ekitike is a French professional footballer who plays as a striker for Premier League club Liverpool and the France national team.\n"
        },
        "description": "French footballer",
        "@type": [
          "Thing",
          "Person"
        ],
        "name": "Hugo Ekitike"
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 291.3173828125,
      "result": {
        "name": "Hugo TSR",
        "description": "Rap music artist",
        "@id": "kg:/m/012rmztm",
        "@type": [
          "Person",
          "Thing"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "result": {
        "name": "Hugo Gaston",
        "detailedDescription": {
          "articleBody": "Hugo Gaston is a French professional tennis player. His career high ATP ranking in singles is world No. 58 which he achieved on 11 July 2022 and in doubles is world No. 220 which he achieved on 16 May 2022. ",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_Gaston"
        },
        "description": "French tennis player",
        "@id": "kg:/g/11hbpdmt1n",
        "@type": [
          "Person",
          "Thing"
        ]
      },
      "@type": "EntitySearchResult",
      "resultScore": 271.6883544921875
    },
    {
      "result": {
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Victor-Marie Hugo, vicomte Hugo was a French Romantic author, poet, essayist, playwright, journalist, human rights activist and politician. He is one of the most revered French writers in history.\nHis most famous works are the novels The Hunchback of Notre-Dame and Les Misérables. In France, Hugo is known for his poetry collections, such as Les Contemplations and La Légende des siècles. Hugo was at the forefront of the Romantic literary movement with his play Cromwell and drama Hernani. ",
          "url": "https://en.wikipedia.org/wiki/Victor_Hugo"
        },
        "name": "Victor Hugo",
        "@id": "kg:/m/01vh096",
        "description": "Author and former Deputy of the French National Assembly",
        "@type": [
          "Person",
          "Thing"
        ]
      },
      "@type": "EntitySearchResult",
      "resultScore": 253.32490539550781
    },
    {
      "resultScore": 238.18017578125,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Thing",
          "Person"
        ],
        "@id": "kg:/m/0d1b_",
        "description": "Venezuelan Politician",
        "name": "Hugo Chávez",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Ch%C3%A1vez",
          "articleBody": "Hugo Rafael Chávez Frías was a Venezuelan politician, revolutionary, and military officer who was the president of Venezuela from 1999 until his death in 2013. ",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        }
      }
    },
    {
      "result": {
        "name": "Hugo Camberos",
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Camberos Figueroa is a Mexican professional footballer who plays as a winger for Liga MX club Guadalajara and the Mexico national team.",
          "url": "https://en.wikipedia.org/wiki/Hugo_Camberos"
        },
        "@id": "kg:/g/11sx6xll6x",
        "@type": [
          "Thing",
          "Person"
        ],
        "description": "Mexican footballer"
      },
      "@type": "EntitySearchResult",
      "resultScore": 237.29359436035159
    },
    {
      "result": {
        "description": "American singer-songwriter and YouTuber",
        "detailedDescription": {
          "articleBody": "Rebecca Renee Black is an American singer, songwriter and YouTuber. She gained extensive media coverage when the music video for her 2011 debut single \"Friday\" went viral on YouTube and various social media sites. ",
          "url": "https://en.wikipedia.org/wiki/Rebecca_Black",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "@id": "kg:/m/0gjd8f0",
        "@type": [
          "Thing",
          "Person"
        ],
        "name": "Rebecca Black"
      },
      "@type": "EntitySearchResult",
      "resultScore": 224.12693786621091
    },
    {
      "resultScore": 208.728271484375,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Thing",
          "Person"
        ],
        "description": "Spanish footballer",
        "name": "Hugo Duro",
        "@id": "kg:/g/11dfxp5twf",
        "detailedDescription": {
          "articleBody": "Hugo Duro Perales is a Spanish professional footballer who plays as a striker for La Liga club Valencia.",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://en.wikipedia.org/wiki/Hugo_Duro"
        }
      }
    },
    {
      "@type": "EntitySearchResult",
      "result": {
        "@id": "kg:/m/0ksdn0",
        "@type": [
          "Thing",
Call this method on live data and see the result. Experiment with authorization and field settings. For help, check the APIs Explorer documentation.
Request parameters
ids
indent
languages
limit
prefix
query
types
Show standard parameters
Credentials
How do I get the credentials I need?
Use an API key or OAuth 2.0 to request or verify permissions.
Learn more
An API key is a unique string that lets you access an API.
200

    {

      "resultScore": 196.48301696777341,

      "@type": "EntitySearchResult",

      "result": {

        "detailedDescription": {

          "articleBody": "Joe Lycett is a British comedian, television presenter, consumer rights advocate and artist. He has appeared on many TV shows, including Live at the Apollo, Taskmaster, Never Mind the Buzzcocks, 8 Out of 10 Cats, QI, as the announcer on Saturday BBC One show Epic Win, the narrator for Ibiza Weekender and as the presenter on BBC Two's The Great British Sewing Bee, and Channel 4's Joe Lycett's Got Your Back and Travel Man. ",

          "url": "https://en.wikipedia.org/wiki/Joe_Lycett",

          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"

        },

        "@type": [

          "Person",

          "Thing"

        ],

        "description": "British comedian and TV show host",

        "name": "Joe Lycett",

        "@id": "kg:/m/0h3wxws"

      }

    },

    {

      "result": {

        "name": "Hugo Sánchez",

        "description": "Mexican former footballer",

        "@id": "kg:/m/0kzk4",

        "@type": [

          "Thing",

          "Person"

        ],

        "detailedDescription": {

          "articleBody": "Hugo Sánchez Márquez is a Mexican former professional footballer and manager, who played as a forward. A prolific goal scorer known for his spectacular strikes and volleys, he is widely regarded as the greatest Mexican footballer of all time, one of the best players of his generation, and one of the greatest strikers of all time. ",

          "url": "https://en.wikipedia.org/wiki/Hugo_S%C3%A1nchez",

          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"

        }

      },

      "resultScore": 177.57533264160159,

      "@type": "EntitySearchResult"

    },

    {

      "resultScore": 173.40907287597659,

Terms | Privacy Policy

          "Person"
        ],
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Orlando Gatti was an Argentine football goalkeeper who played in the Argentine Primera División for 26 seasons and set a record of 765 league and 52 international appearances, totaling 817 games played. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_Gatti"
        },
        "description": "Argentine football player",
        "name": "Hugo Gatti"
      },
      "resultScore": 207.3138122558594
    },
    {
      "resultScore": 196.48301696777341,
      "@type": "EntitySearchResult",
      "result": {
        "detailedDescription": {
          "articleBody": "Joe Lycett is a British comedian, television presenter, consumer rights advocate and artist. He has appeared on many TV shows, including Live at the Apollo, Taskmaster, Never Mind the Buzzcocks, 8 Out of 10 Cats, QI, as the announcer on Saturday BBC One show Epic Win, the narrator for Ibiza Weekender and as the presenter on BBC Two's The Great British Sewing Bee, and Channel 4's Joe Lycett's Got Your Back and Travel Man. ",
          "url": "https://en.wikipedia.org/wiki/Joe_Lycett",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "@type": [
          "Person",
          "Thing"
        ],
        "description": "British comedian and TV show host",
        "name": "Joe Lycett",
        "@id": "kg:/m/0h3wxws"
      }
    },
    {
      "result": {
        "name": "Hugo Sánchez",
        "description": "Mexican former footballer",
        "@id": "kg:/m/0kzk4",
        "@type": [
          "Thing",
          "Person"
        ],
        "detailedDescription": {
          "articleBody": "Hugo Sánchez Márquez is a Mexican former professional footballer and manager, who played as a forward. A prolific goal scorer known for his spectacular strikes and volleys, he is widely regarded as the greatest Mexican footballer of all time, one of the best players of his generation, and one of the greatest strikers of all time. ",
          "url": "https://en.wikipedia.org/wiki/Hugo_S%C3%A1nchez",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        }
      },
      "resultScore": 177.57533264160159,
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 173.40907287597659,
      "result": {
        "description": "Belgian footballer",
        "@id": "kg:/g/11c3ywb0fx",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Cuypers",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Cuypers is a Belgian professional footballer who plays as a striker for Liga MX club Monterrey and the Belgium national team."
        },
        "name": "Hugo Cuypers",
        "@type": [
          "Thing",
          "Person"
        ]
      },
      "@type": "EntitySearchResult"
    },
    {
      "resultScore": 171.74786376953119,
      "@type": "EntitySearchResult",
      "result": {
        "description": "Spanish singer",
        "@type": [
          "Person",
          "Thing"
        ],
        "@id": "kg:/m/0nhc5pn",
        "name": "Hugo Salazar"
      }
    },
    {
      "resultScore": 170.283935546875,
      "@type": "EntitySearchResult",
      "result": {
        "@type": [
          "Thing",
          "Person"
        ],
        "detailedDescription": {
          "articleBody": "Hugo González Peña is a Spanish professional basketball player for the Boston Celtics of the National Basketball Association.",
          "url": "https://en.wikipedia.org/wiki/Hugo_Gonz%C3%A1lez_(basketball)",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "@id": "kg:/g/11s90y03fj",
        "name": "Hugo González",
        "description": "Boston Celtics guard"
      }
    },
    {
      "@type": "EntitySearchResult",
      "resultScore": 168.36003112792969,
      "result": {
        "@id": "kg:/m/027wjbx",
        "@type": [
          "Person",
          "Thing"
        ],
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_Lloris",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Hugo Hadrien Dominique Lloris is a French professional footballer who plays as a goalkeeper for Major League Soccer club Los Angeles FC. He is one of the few players who have amassed over 1,000 career appearances.\n"
        },
        "description": "French footballer",
        "name": "Hugo Lloris"
      }
    },
    {
      "resultScore": 166.44343566894531,
      "@type": "EntitySearchResult",
      "result": {
        "@id": "kg:/m/04vrxh",
        "@type": [
          "Person",
          "Thing"
        ],
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Chad_Hugo",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "articleBody": "Charles Edward Hugo is an American record producer. He was one half of the production duo the Neptunes, which he formed alongside Pharrell Williams in 1992. "
        },
        "name": "Chad Hugo",
        "description": "American record producer"
      }
    },
    {
      "@type": "EntitySearchResult",
      "resultScore": 161.2432556152344,
      "result": {
        "@id": "kg:/m/0glqc0x",
        "detailedDescription": {
          "url": "https://en.wikipedia.org/wiki/Hugo_(musician)",
          "articleBody": "Hugo Chakrabongse Levy, known under the mononym Hugo or Thai name Chulachak Chakrabongse is a British Thai actor and singer-songwriter. ",
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License"
        },
        "name": "Chulachak Chakrabongse",
        "@type": [
          "Person",
          "Thing"
        ],
        "description": "Thai actor"
      }
    }
  ]
}
```
## Question 6

**Question 6 -** Trouvez l'identifiant de la ressource qui correspond à un célèbre écrivain français et notez-le


L'identifiant associé est : `kg:/m/01vh096`
## Question 7

**Question 7 -** Effectuez une nouvelle recherche sur cet identifiant afin de récupérer uniquement la fiche de cette personne en français. Le préfixe kg : n'est pas à renseigner dans la recherche

```json
{
  "@context": {
    "goog": "http://schema.googleapis.com/",
    "@vocab": "http://schema.org/",
    "EntitySearchResult": "goog:EntitySearchResult",
    "resultScore": "goog:resultScore",
    "kg": "http://g.co/kg",
    "detailedDescription": "goog:detailedDescription"
  },
  "@type": "ItemList",
  "itemListElement": [
    {
      "resultScore": 253.32490539550781,
      "@type": "EntitySearchResult",
      "result": {
        "name": "Victor Hugo",
        "@id": "kg:/m/01vh096",
        "@type": [
          "Thing",
          "Person"
        ],
        "description": "Écrivain",
        "detailedDescription": {
          "license": "https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License",
          "url": "https://fr.wikipedia.org/wiki/Victor_Hugo",
          "articleBody": "Victor Hugo, né le 26 février 1802 à Besançon et mort le 22 mai 1885 à Paris, est un poète, dramaturge, romancier et dessinateur français associé au romantisme. "
        }
      }
    }
  ]
}
```

## Question 8

**Question 8 -** Copiez-collez le graphe en résultat de l'API et convertissez-le en RDF/XML ([https://www.easyrdf.org/converter](https://www.easyrdf.org/converter))


```xml
<?xml version="1.0" encoding="utf-8" ?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:schema="http://schema.org/"
         xmlns:ns0="http://schema.googleapis.com/">

  <schema:Thing rdf:about="http://g.co/kg/m/01vh096">
    <rdf:type rdf:resource="http://schema.org/Person"/>
    <ns0:detailedDescription>
      <rdf:Description>
        <schema:articleBody rdf:datatype="http://www.w3.org/2001/XMLSchema#string">Victor Hugo, né le 26 février 1802 à Besançon et mort le 22 mai 1885 à Paris, est un poète, dramaturge, romancier et dessinateur français associé au romantisme. </schema:articleBody>
        <schema:license rdf:datatype="http://www.w3.org/2001/XMLSchema#string">https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License</schema:license>
        <schema:url rdf:datatype="http://www.w3.org/2001/XMLSchema#string">https://fr.wikipedia.org/wiki/Victor_Hugo</schema:url>
      </rdf:Description>
    </ns0:detailedDescription>

    <schema:description rdf:datatype="http://www.w3.org/2001/XMLSchema#string">Écrivain</schema:description>
    <schema:name rdf:datatype="http://www.w3.org/2001/XMLSchema#string">Victor Hugo</schema:name>
  </schema:Thing>

  <schema:ItemList rdf:nodeID="genid1">
    <schema:itemListElement>
      <ns0:EntitySearchResult>
        <ns0:resultScore rdf:datatype="http://www.w3.org/2001/XMLSchema#double">2.533249053955078E2</ns0:resultScore>
        <schema:result rdf:resource="http://g.co/kg/m/01vh096"/>
      </ns0:EntitySearchResult>
    </schema:itemListElement>

  </schema:ItemList>

</rdf:RDF>
```
## Question 9

**Question 9 -** Copiez-collez l'URI de la personne dans votre navigateur. Quel résultat observez-vous ?


![Résultat Question 9](./img/Q9.png)

c'est remplacé par "Victor Hugo"


---
# 2. Named Entity Recognition
## Question 10
8948/work of art  
Q16686448/artificial object  
Q7725634/literary work  
Q47461344/written work  
Q15621286/intellectual work  
Q386724/work  
Q17537576/creative wor
**Question 10 -** Quels résultats observez-vous ? Quel est selon vous l'ancêtre du Knowledge Graph ? (Ne pas faire une copie écran. Décrire avec des mots les résultats observés)

Dans un premier temps, on voit différentes phrases, ce sont des explications du texte que le sytème à produit, il explique le texte, ce qu'il en a déterminé.

La page mets en lumière les différents mots-clés *(Victor Hugo, roman, 1862, romantisme, etc...)* qui, lors du survol à la souris, montre différentes informations notamment le type, le lien Wikipedia, le `Freebase ID`, et autre. La page représente également les différentes catégories associées au texte *(arts, culture, entertainment, etc...)* mais également les différents topics *(Victor Hugo, Novel, Literature, Philosophy, etc...)*, les catégories et topics ont à côté d'eux une valeur comprise entre `0` et `1`, cette valeur représente le taux de confiance du système quand au fait que la catégorie ou le topic soit bien associé au texte.

Par exemple, le système est sur à 100% que Victor Hugo est un topic *(ce qui est vrai comme c'est l'écrivain)*, mais seulement à 30% que c'est un roman français *(bon après c'est littéralement écrit dans le texte mais on lui en veut pas)*.

Et enfin on retrouve différentes informations sur le texte que le système à déterminer comme l'auteur, le personnage principale, les sujets du livre, et autres.

Le Freebase ID étant le même que l'ID du Knowledge Graph, l'ancêtre du Knowledge Graph est donc Freebase
## Question 11

**Question 11 -** Copiez-collez l'URI Wikidata de Victor Hugo dans votre navigateur. Qu'observez-vous ?


L'URI est : https://www.wikidata.org/wiki/Q535

Cela ramène vers la page Wikidata de Victor Hugo, car ce qui est montré est un URL, et un URI est un URL.
## Question 12

**Question 12 -** En vous basant sur le schéma standard utilisé par le Knowledge Graph, répondez aux questions suivantes :

- De quel type est la ressource ayant pour id Q180736 ?
- Quelle relation permet de l'associer à la ressource ayant pour id Q535 ?


Le type de la ressource est : `literary work`

La relation est `author`, ci-dessous l'image provenant de la page Wikidata de `Q180736` :

![Résultat Question 12](./img/Q12.png)


---
# 3. Microdata
## Question 13

**Question 13 -** Se rendre sur [https://validator.schema.org/](https://validator.schema.org/) qui permet de visualiser et valider la structuration Microdata d'une page Web

Promis je l'ai fais

## Question 14

**Question 14 -** Utilisez ce validateur pour analyser cette page de [Recette de tarte au citron](https://www.marmiton.org/recettes/recette_key-lime-pie-le-vrai_88803.aspx)


Il n'a détecté aucune erreur ni avertissement, mais il a trouvé deux choses, une `recette`, et une `liste d'objet`.

Pour chacune des "catégories", on a différents paramêtres, notamment le type, l'identifiant, le nom, des images, des ingrédients *(pour recette)*. Pour la liste d'objet, c'est une liste des différentes autres recettes potentiellement liées.

## Question 15

**Question 15 -** Quel est le type schema.org associé à cette recette ?


Le type est `Recipe` (vraiment)

![Résultat Question 15](./img/Q15.png)
## Question 16

**Question 16 -** Dans un nouvel onglet, ouvrir la page de documentation Schema.org de ce type

Le lien est : https://schema.org/Recipe

## Question 17

**Question 17 -** Comparez la documentation Schema.org et les éléments de structuration analysés détectés dans la page


On remarque que certains des paramètres présents dans la documentation sont également présents dans les éléments, mais pas tout, certainement parce qu'il n'y a pas tout qui est indiqué, ou que le système n'a pas tout retrouvé.
## Question 18

**Question 18 -** Quelles propriétés permettent à Google d'afficher le snippet de notation ?


C'est la propriété `aggregateRating` de la `Recipe`, qui est un objet de type `AggregateRating`. Elle contient :

- `ratingValue` : la note moyenne, `4.8`
- `reviewCount` : le nombre d'avis, `19`
- `bestRating` et `worstRating` : les bornes de la note, `5` et `1`

Google affiche donc « 4,8 ★★★★★ (19) » grâce à `ratingValue` pour la note et les étoiles, et à `reviewCount` pour le nombre entre parenthèses.

## Question 19

**Question 19 -** Quelle propriété permet à Google d'afficher la durée de la recette ?


C'est la propriété `totalTime`, qui vaut `PT45M`, soit 45 minutes. Elle correspond au « 45 min » affiché dans le snippet.

On trouve aussi `prepTime` (`PT20M`) et `cookTime` (`PT25M`), et 20 + 25 = 45, donc tout est cohérent.

## Question 20

**Question 20 -** Retrouvez ces propriétés dans le code source HTML de la page. Testez d'autres utilitaires, tels que :

- [https://classyschema.org/Visualisation](https://classyschema.org/Visualisation) (visualisation en liste ou en graphe)
- [https://search.google.com/test/rich-results?](https://search.google.com/test/rich-results?)


Dans le code source (`Ctrl + U`), les propriétés ne sont pas en Microdata (pas d'attributs `itemprop` dans les balises HTML). Elles sont regroupées en **JSON-LD** dans une balise `<script type="application/ld+json">`, qui contient un `@graph` avec plusieurs nœuds (`NewsMediaOrganization`, `WebSite`, `BreadcrumbList`, `WebPage`, `ImageObject`, `ItemList` et `Recipe`).

Extrait du nœud `Recipe` :

```json
{
  "@type": "Recipe",
  "name": "Key Lime Pie (le vrai) : la meilleure recette",
  "prepTime": "PT20M",
  "cookTime": "PT25M",
  "totalTime": "PT45M",
  "recipeYield": "6 personnes",
  "aggregateRating": {
    "@type": "AggregateRating",
    "reviewCount": 19,
    "ratingValue": 4.8,
    "worstRating": 1,
    "bestRating": 5
  }
}
```

- **ClassySchema** affiche les mêmes données sous forme de liste ou de graphe. On voit bien la `Recipe` au centre, reliée à ses sous-objets : `AggregateRating`, `NutritionInformation`, `Person` (l'auteur) et les `HowToStep` des instructions.
- **Le test des résultats enrichis de Google** indique quels résultats enrichis la page peut obtenir dans Google. Ici, c'est la *recette* (avec la note, la durée et l'image), plus le *fil d'Ariane* grâce à la `BreadcrumbList`.

## Question 21

**Question 21 -** Analysez de la même manière la page Web Allociné de votre film favori (si vous n'en avez pas : de [Casino Royale](https://www.allocine.fr/film/fichefilm_gen_cfilm=58525.html))


Comme pour Marmiton, les données sont en JSON-LD dans un `@graph`. Le validateur détecte plusieurs éléments : `NewsMediaOrganization` (AlloCiné), `WebPage`, `Movie`, `VideoObject` et plusieurs `Person`.

L'élément principal est le `Movie` (la `WebPage` pointe dessus avec `mainEntity`). On y trouve entre autres :

- `name` : Casino Royale
- `duration` : `PT02H18M00S`
- `genre` : Espionnage, Action, Thriller
- `director`, `creator` et `musicBy` : des références vers des `Person`
- `actor` : une liste de `PerformanceRole` qui associe chaque acteur au personnage qu'il joue (`characterName` : James Bond, Vesper Lynd, Le Chiffre, M, Felix Leiter)
- `trailer` : une référence vers un `VideoObject` (la bande-annonce)
- `aggregateRating` : note de `4.1` sur `5`, avec `65351` notes et `2821` critiques
- `titleEIDR` : l'identifiant EIDR du film, un registre international de contenus audiovisuels

## Question 22

**Question 22 -** Répondez aux questions suivantes :

- Quelle est l'URI du type de cette ressource ?
- Quel est le nom de la norme utilisée pour encoder la durée ?
- Quel est l'URI du type de la ressource trailer video ?
- Quelle est l'URL de la miniature de la ressource trailer video ?


- L'URI du type de la ressource est `https://schema.org/Movie` (`@context` vaut `https://schema.org`, et `@type` vaut `Movie`).
- La durée est encodée avec la norme **ISO 8601** (format des durées). `PT02H18M00S` se lit : `P` = période, `T` = début de la partie heure, puis 02 heures, 18 minutes et 00 secondes. Le film dure donc 2h18.
- L'URI du type de la bande-annonce est `https://schema.org/VideoObject`.
- L'URL de la miniature (propriété `thumbnailUrl`) est : https://fr.web.img3.acsta.net/r_640_360/img/a7/33/a7338da1bf1f0dd3fa9c217ca3195117.jpg
