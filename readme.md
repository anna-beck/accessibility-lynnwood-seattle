# Web Scraping Youtube Video Descriptions Visualization
By Anya Beck

## Accessibility in Lynnwood and Seattle (WA, state)

This project examines how **accessibility** is discussed on Youtube in the context of geographic space. It focuses on two cities in Washington state, Lynnwood and Seattle. The latter tends to see many developments as it is highly populated and has a rather robust ADA department. The former is much less populated but is seeing some rapid development such as light rail extensions and more connected bus routes. These transportation points open a discussion about how accessible the cities are for people with disabilities to traverse.

## Methodology

To capture the data, three search parameters were used for each location:
- *accessibility*
- *ADA*
- *disability access*

Each search was conducted via Selenium youtube crawler in Google Colab. Multiple scrolls were used to capture a sufficient amount of video results. For each video, the meta data and descriptions were scraped to see how these topics are being discussed, and then saved as a CSV. These descriptions were then copy and pasted into a word cloud creator to illustrate the most used terminology for each place.

## Rationale

By comparing large urban spaces like Seattle with smaller, suburuban places like Lynnwood, we can assess how important topics such as accessibility are being discussed. Visualizing this data can highlight how ADA policies and initaitives inform conversation within the communities. 

## Comparison of Results and Possible Reasons for Differences

![Lynnwood Accessibility Word Cloud](img/Lynnwood.png)
*Lynnwood Word Cloud*
![Seattle Accessibility Word Cloud](img/Seattle.png)
*Seattle Word Cloud*

Observing these results, we can see that both have overlap with terminology with words like "Access" and "disabled" but there are some differences.

In the Lynnwood cloud, we can see that the word "Seattle" is actually larger than the word "Lynnwood" suggesting that there are many comparisons made, and that in the conversation, Seattle may still take precedence over these smaller suburban areas. There is also more emphasis on words like "Wheelchair" "Restaraunt" and "Attractions" suggesting that people may be speaking about amenities and features that are important to them that may be lacking.

In the Seattle cloud, "ADA" is a bit smaller than it is in the Lynnwood cloud, and there is more emphasis on the conversation around "Access" with words like "Universal", "Learn" "Facebook" and "Video" suggesting that the focus is more on the actual discussion of disability and access as opposed to specific amenities.

These differences exemplify the varying needs of communities as it pertains to accessibiity. It also underscores the ways in which densely populated urban centers can dominate these conversations, which of course is not a bad thing, but it is important to see where there may be gaps in access and where additional efforts and attention may be focused.

Cities like Seattle are afforded a broader scope of discussion due to its size and media prevalance, but there exists need in other areas as well. 

## Limitations

This project is limited by its scope of using only Youtube search as well as short descriptions rather than actual video content or transcripts. This could be misleading in that descriptions do not capture the full essence of a video. Common words may also be arbitrary given the nature of the platform. Manual filtering was done to exclude words like "Subscribe" because many youtube videos feature this without adding anything meaningful to the content. In the future, it would be beneficial to widen the scope and use other platforms such as article and news sites, or other social media platforms like Twitter, and including the whole of the text as opposed to short blurbs.

## Things of Interest

Before the exercise, I imagined the clouds would look more different but I was surprised by the extent of the overlap, and how much Seattle discourse dominates neighboring areas. This is interesting because it says something about the geography of accessibility in the region but also about the effectiveness, or lack thereof, of certain search algorithms like Youtube.

## Data

The CSV data for Lynnwood and Seattle can be downloaded here:
- [Lynnwood accessibility CSV](assets/lynnwood_accessibility.csv)
- [Seattle accessibility CSV](assets/seattle_accessibility.csv)

