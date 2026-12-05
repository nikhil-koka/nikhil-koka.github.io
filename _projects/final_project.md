---
name: How Are Our Reading Habits Shaped by Our Environment?
tools: [Python, Altair, Vega-Lite]
image: assets/pngs/context1.png
description: Exploring the popularity of fantasy subgenres in Seattle.
custom_js: [vega.min, vega-lite.min, vega-embed.min, justcharts]
---

# How Are Our Reading Habits Shaped by Our Environment?

**Author: Nikhil Koka**

## Introduction

As someone that tries to make a habit of reading, I was interested in examining how other people interact with my most read genre, fantasy. One of the main things that you see in the news when it comes to reading is that America is going through a literacy crisis. Part of this is might be due to new forms of entertainment that are better at capturing attention or it could be that reading as a skill is becoming less of a neccessity to function in our society. I also wanted to see what people who were similar to me (i.e. read the same genre) were reading. To examine both of these, I filtered the dataset to just fantasy book checkouts over the past 10 years. From there I then further filtered it to include the ten most popular sub-genres within fantasy. This is so that we can see what people who read fantasy are hoping to read when they pick up a fantasy book. The data for this visualization comes from the Seattle Public Library system that contains all checkout data for Seattles 27 libraries. There are 556,000 checkouts contained in the dataset.

## The Popularity of Fantasy Subgenres

Plotted below are the ten most popular sub-genres within fantasy. One thing to note is that graphic novels were filtered out. This was because they are not intrinsically a genre and served more to confuse the visual rather than provide a stronger conclusion. Each color corresponds to a different sub-genre. In order to view a specific sub-genres line more clearly, try clicking on the sub-genre in the legend. To de-select a genre click in the blank space of the legend. 

<vegachart schema-url="{{ site.baseurl }}/assets/json/genre_over_time.json" style="width: 100%"></vegachart>

The clear most popular sub-genre is magic, which makes sense as nearly all fantasy has some form of magic within it. Where it gets more interesting is in the smaller sub-genres. we can see that science went from being one of the most popular sub-genres to one of the least popular. This could be due to less interest in science in general or possibly that scientific topics do not entertain people as much as the other genres that are being written. I have seen it said that people read fantasy to read things that do not exist in our world. It that is the case, then maybe the decline in science reading is because science has become advanced to a point where the science sub-genre feels less fastastical. Another sub-genre that is interesting to look at is the romance one. It went from having the lowest checkouts to the second highest only behind magic. As someone who occassionally sees literary content on social media, this makes sense. It seems like there has been a meteoric rise in the popularity of romance novels. One possible reason for this is that they are easily digestable, typically having the lowest page count of any genre. To me this could potentially indicate another symptom of the literacy crisis, where more complex topics are slowly falling out of favor in exchange for easy reads. It could also be the case that romance is simply gaining popularity and this would be the case whether people were reading less or not. The final thing that I want to point out in the graph is the two large drops in checkouts, one in mid-2020 and the other in mid-2024. The first drop corresponds pretty clearly with the Covid-19 pandemic, where nearly every establishment was shutdown. The second drop has more of an interesting story. On May 25th, 2024, the Seattle Public Library System experience a ransomware attack that shutdown systems across all 27 branches. This attack pretty much crippled the libraries ability to check-out materials through their online system, requiring them to do checkouts by logging them manually on paper. This is also why the checkouts don't drop to zero. As part of the cyber attack the library paid around one million dollars to computer technicians, lawyers, and investigators. Stories like these are somewhat saddening to see as the library is a public good that only serves to benefit its patrons. The money that the library had to pay could have been spent on new books or programs but instead had to be spent on something that should have been completely unnecessary. Given that we are already experiencing problems getting people to read, events like this only make things harder for readership to increase.

## What Happened in 2024?

On May 25th, 2024, the Seattle Public Library System experience a ransomware attack that shutdown systems across all 27 branches. This attack pretty much crippled the libraries ability to check-out materials through their online system, requiring them to do checkouts by logging them manually on paper. This is also why the checkouts don't drop to zero. As part of the cyber attack the library paid around one million dollars to computer technicians, lawyers, and investigators. Stories like these are somewhat saddening to see as the library is a public good that only serves to benefit its patrons. The money that the library had to pay could have been spent on new books or programs but instead had to be spent on something that should have been completely unnecessary. Given that we are already experiencing problems getting people to read, events like this only make things harder for readership to increase.

## Changing Reading Habits

<img src="{{ site.baseurl }}/assets/pngs/context1.png" width="100%">

In the visualization above we can see average 6th grade literacy when compared to peers. The context that I want to highlight is that the county where our data comes from, King County in Washington, is actually above the standard reading level at 1.05 grades above. What this tells us is that the slow increase in checkouts that we see in the Seattle Library data may not be fully applicable to libraries across the United States. What it does tell us though, is that the literacy problem is not as hopeless as it seems. There are still many areas across the country that have strong readers and likely high library checkouts as well, if Seattle is anything to go by. But what might be important to point out is the potential connection of a well-funded library system and reading level. Many of the areas that have above average reading levels are in wealthier counties around or in cities. If there is one conclusion to take from this, it could be that we need to invest more into our libraries, especially if we want our youth to be stronger readers. 

Source: Jeremy Ney (@AmericanInequality)

<img src="{{ site.baseurl }}/assets/pngs/context2.png" width="100%">


On this visualization we can zoom out and take a wider look at what genres are generally published. In the graph we can see how many books were published to each genre as listed by Goodreads. Something interesting is how romance was consistently one of the most published genres, competing with fantasy every year. It could be that the increase in romance novels in fantasy is something that is simply because those two genres have just been incredibly popular recently and naturally have begun to have some overlap. However, I don't think that this rules out the possibility of the genre being a simpler read and therefore more appealing to many readers. 

<a href="{{ site.baseurl }}/assets/pngs/context3.png" target="_blank">
    <img src="{{ site.baseurl }}/assets/pngs/context3.png"
         style="width: 150%; max-width: none; margin-left: -25%;">
</a>

<p style="text-align: center; font-size: 13px;">
    Click the visualization to enlarge it.
</p>

In this visualization we can see how different genres were rated over the past five years. Two standouts for me in this graph are 2024 and 2026's ratings. The top three genres in 2024 could be due to the fact that 2024 was oneof th most influential election years and extremely political. This could mean that it was a year where there was a lot of high-quality historical books being published. This also ties into 2025 where the most highly rated book category was dystopia. This lends further credence to the idea that 2024's top genres were at least in some part due to politics. There has been an increase of people online comparing our current societal landscape as a dystopia, and it seems like that is being reflected in peoples reading habits. It also makes me wonder if, just as romance bled into the fantasy genre, if dystopia or historical elements will become more prevalent in fantasy. 

Source: Zoe Droulias (Data from Goodreads)

## What can we takeaway?

The biggest thing that I want to highlight is how what we read is shaped by our environment. That can be found in nearly every example mentioned above. Whether is is a physical barrier in the environment like a libraries' online system being shutdown or a more internal one like a lack of motivation to read due to the abundance of easier entertainment. The effects of our environment do not only influence how often we read, but what we read. As seen in the genre ratings, the genres that we enjoy are influenced by what we experience in our world. So, if we want readership to increase, it means both changing the physical problems as well as the common interal barriers to reading. 

## Data and Methods

The data for the sub-genre visualization came from the Seattle Public Library's open data portal. It can be found here: https://data.seattle.gov/Community-and-Culture/Checkouts-by-Title/tmmm-ytt6/about_data

To narrow down the amount of data that was going to be analyzed, I filtered the data to only include physical books that were tagged as fantasy from 2015 to 2026. This left me with a little over 550,000 rows. I first got a count of which genres tags were the most checked out. From there, I grouped the data by the ten most popular subjects and by month. The visualization was made from there.

The reading level visualization comes from Jeremy Nay at American Inequality with teh data to make the visualization coming from The Educational Opportunity Project at Stanford. The link to the article and visualization can be found here: https://americaninequality.substack.com/p/literacy-and-inequality

The final two visualization both come from Zoe Droulias who web scraped Goodreads data in order to map out how often each genre was published on Goodreads and how specific genres were rated. The link to the github repository for that project can be found here: https://github.com/zcoder365/ReadingTrendAnalysis/blob/main/goodreads/ 

The figures used in this report are figure 9 and average rating per genre per year. 

<div class="left">
{% include elements/button.html link="https://data.seattle.gov/Community-and-Culture/Checkouts-by-Title/tmmm-ytt6/data_preview" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/nikhil-koka/nikhil-koka.github.io/blob/main/python_notebooks/final_project.ipynb" text="The Analysis" %}
</div>