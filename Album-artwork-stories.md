Our reviews sometimes feature album artwork credits, which provide information about who designed the cover art and what the story behind it is. These usually comprise of a few sentences and a link to a source. This is an optional part of reviews and remains a work in progress. 

Here is an album artwork credit in the wild:

![Example of an Audioxide album artwork credit on their review of 'Abbey Road' by the Beatles](https://audioxide-wiki.neocities.org/Images/album-artwork-credit-example.png)

There are two values needed for this in review files. ```artworkCredit``` is for the story, ```artworkCreditSource``` is for the source. The latter is optional.

The _Audioxide_ website generates the opening section of the artwork credit. This is a workaround to allow for italics on the album name. This means the ```artworkCredit``` value starts by finishing a sentence. For example, on the review of _Abbey Road_ by The Beatles shown above, the website uses the `albumName` and `artistName` values to generate 'The album artwork of _Abbey Road_ by The Beatles'. The credit therefore only requires the following:

```yaml
artworkCredit: was designed by English art director John Kosh and features a photograph taken by Iain Macmillan. Inspired by a Paul McCartney sketch, the shot was one of six from a ten-minute window in which Macmillan balanced on a stepladder in the middle of Abbey Road while a policeman held up traffic behind him.
artworkCreditSource: https://www.beatlesbible.com/1969/08/08/the-abbey-road-cover-photography-session/
```
This allows the site to present the complete credit: 

> The album artwork of _Abbey Road_ by The Beatles was designed by English art director John Kosh and features a photograph taken by Iain Macmillan. Inspired by a Paul McCartney sketch, the shot was one of six from a ten-minute window in which Macmillan balanced on a stepladder in the middle of Abbey Road while a policeman held up traffic behind him.

Providing a link to a reputable source via `artworkCreditSource` is optional but highly encouraged. Not having one is only ok if **a)** the album doesn't exist (e.g. _Meet The Be Sharps_ by The Be Sharps), or **b)** we found out the information ourselves and are in fact the main source. 

