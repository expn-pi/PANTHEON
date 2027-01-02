# Data about real people

This document keeps data about real people, with their sources. Some of it has already helped to define the [notation](Notation.md), and the rest is still to be used. It only has data: the rules are in the notation.

## How the data is collected

The sections on height and gender do not follow all of these rules yet.

- **Every value comes from a source that was read.** When only the abstract was read, or when the value comes from another paper that mentions it, the text says so.
- **The values stay as they were published**, in the original unit, without being adapted to the scales of the notation.
- **The text says how each value was obtained**: measured, calculated by a model, or judged by eye.
- **When the studies disagree, all the results are shown**, with what may explain the difference.
- **Each conclusion has a level of confidence**: high, when studies with different methods agree; medium, when there is only one kind of evidence; low, when the studies disagree.
- **General sites, such as Wikipedia, only help to find the studies.** When one of them is the only source of a value, the text says so.

## Height

Sources checked on 2026-12-30.

| Data | Value | Source |
|---|---|---|
| The shortest adult ever measured, Chandra Bahadur Dangi, in 2012 | 54.6 cm | [Guinness World Records](https://www.guinnessworldrecords.com/world-records/67521-shortest-man-ever) |
| The tallest person ever measured, Robert Wadlow, in 1940 | 272 cm | [Guinness World Records](https://www.guinnessworldrecords.com/world-records/tallest-man-ever) |
| World average of the men born in 1996 | 171 cm | [Our World in Data](https://ourworldindata.org/human-height) |
| World average of the women born in 1996 | 159 cm | [Our World in Data](https://ourworldindata.org/human-height) |

In these averages, a woman has 93% of the height of a man. The two records are of men, so the notation uses this proportion to get the extremes of a woman.

## Hair

Sources checked on 2026-12-30, 2027-01-01 and 2027-01-02. The list at the end of this section says what was read of each one.

The color of the hair comes from the melanin inside each hair. There are two types: eumelanin, from brown to black, and pheomelanin, from yellow to red ([Itou et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6696507/)). The surface of the hair reflects another part of the light, which is the shine. It is not the color of the hair, but some instruments [measure the two together](#the-hair-colors-in-people-and-in-the-industry).

The tint is almost the same in all natural hair. What changes is how light and how saturated the color is, as [the measured colors](#the-measured-hair-colors) show.

| What changes | How it changes the color | Confidence | Sources |
|---|---|---|---|
| **The amount of melanin** | From white, with none, to blond, brown and black, with the most | High | [Arnaud and Boré 1981](https://library.scconline.org/v032n03/41), [Borges 2001](https://collections.lib.utah.edu/dl_files/72/01/7201f61281aed155eb4ff88d43f95d448c3f53eb.pdf), [Ito and Wakamatsu 2011](https://doi.org/10.1111/j.1468-3083.2011.04278.x) |
| **The type of melanin** | The more pheomelanin, the redder the hair. Red hair has much more of it than the others | High | [Borges 2001](https://collections.lib.utah.edu/dl_files/72/01/7201f61281aed155eb4ff88d43f95d448c3f53eb.pdf), [Ito and Wakamatsu 2011](https://doi.org/10.1111/j.1468-3083.2011.04278.x) |
| **The white hairs** | Gray hair is mostly a mix of white hairs and hairs with color | High | [Porter and Fouweather 1975](https://library.scconline.org/v026n06/39), [Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/), [Jo et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6029974/) |
| **The light of the sun** | With time, it makes the hair lighter, and brown hair more than red | Medium: only shown with lamps, in the laboratory | [Wolfram and Albrecht 1987](https://library.scconline.org/v038n03/36) |

### The most common hair colors

| Data | Value | Source |
|---|---|---|
| People with black or brown hair | more than 90% of the world | [MedlinePlus Genetics](https://medlineplus.gov/genetics/understanding/traits/haircolor) |
| People with black or brown hair, among 6,357 from five countries of Latin America | about 80% | [Adhikari et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6341102/) |
| The most common colors among 2,057 people from 23 regions, judged by eye | black and dark brown | [Lozano et al. 2017](https://pubmed.ncbi.nlm.nih.gov/27506896/) |
| The most common color alone | black | [Wikipedia](https://en.wikipedia.org/wiki/Black_hair) |

The first three sources count black together with brown. Only Wikipedia, which is a weaker source, puts black alone in the first place.

Most of the variety is in people of European origin. In the others, blond and red hair are rare ([Mengel-From et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2810292/)). Two studies counted the colors in groups of European origin, judged by eye. The percentages were calculated here:

| Place | People | Black | Brown | Blond | Red | White |
|---|---|---|---|---|---|---|
| Scotland ([Mengel-From et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2810292/)) | 133 | 17% | 47% | 20% | 15% | not counted |
| Australia ([Vaughn 2010](https://vuir.vu.edu.au/15540/)) | 196 | 5% | 68% | 19% | 7% | 1% |

### The measured hair colors

The study that describes the colors best measured 26 locks of natural hair, chosen to go from black to white and from ashen blond to bright red. Its instrument separated the shine, so these are the colors of the hair alone ([Den Beste and Moyer 1968](https://library.scconline.org/v019n09/37)). The authors compared them with two older studies, and the three cover about the same range.

Each color has three numbers:

- **The luminosity** is how light the color is. It goes from about 2% to 90%.
- **The purity** is how saturated it is. It goes from about 10% to nearly 60%.
- **The dominant wavelength** is the tint. It goes from 581 to 606 nm, which is an orange yellow, and most locks are between 586 and 588 nm.

So the tint is almost always the same, and the other two numbers separate the colors. The more purity, the warmer the hair: the red ones have the most, and the black and the white ones have the least.

| Hair | Luminosity | Purity | Dominant wavelength | On a screen |
|---|---|---|---|---|
| Black, the darkest | 1.8% | about 13% | 596 nm | `#2C2220` |
| Dark brown | 5.1% | 32.5% | 587 nm | `#503C2E` |
| Dark ashen brown | 6.6% | 33.2% | 587 nm | `#5B4435` |
| Dark warm brown | 7.3% | 39.8% | 591 nm | `#674434` |
| Ashen brown | 10.7% | 31% | 588 nm | `#725646` |
| Warm blond | 23.3% | 38.7% | 586 nm | `#A57C5C` |
| Ashen blond | 26.8% | 33.1% | 584 nm | `#A98769` |
| Light blond | 68.2% | 25.1% | 586 nm | `#FCCFB0` |
| White, the lightest | 90% | about 14% | 588 nm | `#FFEDDB` |
| Dark red | 8.3% | 49.9% | 590 nm | `#714830` |
| Light red | 18.8% | about 46% | 587 nm | `#9C6E4C` |
| The most saturated red | 7.8% | about 59% | 594 nm | `#774028` |

The names are those of the study, except for the extremes. Where it says "about", the purity was read from the position of a point in its Table I. For the most saturated red, its Table V says 46%.

The colors for the screen are approximate. They were calculated here with the illuminant C, because the reference light was not found in the study.

### The hair colors in people and in the industry

In a study in Australia, the color was measured on the heads of 196 people, who were then divided into five groups by the numbers, and not by the name of the color ([Vaughn 2010](https://vuir.vu.edu.au/15540/), Tables 3.2 and 3.5). In CIELAB, L* is how light the color is, from 0 to 100, a* is how red it is, and b* is how yellow. The reference is the light of the screens (D65):

| Group | People | Names given by the researcher | L* | a* | b* |
|---|---|---|---|---|---|
| Dark | 86 | 62 dark brown, 16 light brown, 8 black | 30.41 | 1.70 | 1.80 |
| Medium | 68 | 41 light brown, 15 dark brown, 10 blond, 2 red | 35.46 | 3.22 | 4.82 |
| Fair | 32 | 29 blond, 3 red | 46.80 | 4.42 | 11.19 |
| Red | 8 | 8 red | 39.58 | 8.29 | 12.79 |
| White | 2 | 2 white | 74.62 | 0.26 | 7.57 |

The numbers depend a lot on the instrument:

- The one of this study [adds the shine](https://sensing.konicaminolta.asia/?p=2416), which makes dark hair lighter.
- In Scotland, with another one, the L* of dark hair went from 16.90 to 29.80 ([Mengel-From et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2810292/)).
- In a report from the United States, the averages by origin went from 1.32 to 3.52, which is almost black in everyone ([Norton 2019](https://www.ojp.gov/pdffiles1/nij/grants/252861.pdf), Table 4).
- Photographs are not reliable either: those of the same people of Australia were 31 points lighter than the instrument, on average.

The hair color industry has its own table, made from thousands of samples. It follows the levels written on the boxes of dye, from 1, black, to 10, the lightest blond. Its L, of the Hunter scale, is also how light the color is ([US patent 6,437,863](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6437863), Table VI):

| Level | Color | L |
|---|---|---|
| 1 | black | 0 to 14 |
| 2 and 3 | dark brown | 14 to 19 |
| 4 | brown | 19 to 22 |
| 5 | medium brown | 22 to 27 |
| 6 | medium blond | 27 to 31 |
| 7 | light blond | 31 to 36 |
| 8 | lighter blond | 36 to 40 |
| 9 and 10 | the lightest blond | 40 to 80 |

Each level goes from cool to warm, and very warm hair is called red. Gray hair has its own rows: L from 23 to 27 when it is 40% to 60% gray, and from 27 to 50 when it is 70% to 90%. The patent does not say whether all the samples were natural.

### The pigment of the hair

From black to blond, the color depends mostly on how much melanin there is, and little on its type. This is the conclusion of [Borges 2001](https://collections.lib.utah.edu/dl_files/72/01/7201f61281aed155eb4ff88d43f95d448c3f53eb.pdf), with 44 people, and other studies agree ([Vaughn 2010](https://vuir.vu.edu.au/15540/), [Ito and Wakamatsu 2011](https://doi.org/10.1111/j.1468-3083.2011.04278.x), [Itou et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6696507/)):

| Hair | Melanin, in % of the hair | Part of it that is pheomelanin |
|---|---|---|
| Black | 2 | about 1% |
| Brown | 1.1 | about 5% |
| Blond | 0.06 | about 5% |
| Red | 0.3 | about 33% |
| Without pigment | 0 | – |

The amounts are of hair from Japan, Italy, Scandinavia and Ireland, in this order ([Arnaud and Boré 1981](https://library.scconline.org/v032n03/41), Table VII). The parts are averages of the 44 people.

Red hair is the least certain. Another study found about the same amount of the two types in it ([Ito and Wakamatsu 2011](https://doi.org/10.1111/j.1468-3083.2011.04278.x)), and the first column may leave out part of its pheomelanin.

These are the averages by origin, in each milligram of hair ([Lasisi et al. 2016](https://www.amnh.org/content/download/410511/5944743/file/Lasisi%20-%202016%20-%20Quantifying%20variation%20in%20human%20scalp%20hair.pdf), Table 2):

| Origin of the people | People | Melanin |
|---|---|---|
| Africa | 18 | 23.21 µg |
| African Diaspora | 13 | 23.75 µg |
| Asia | 12 | 20.28 µg |
| Europe | 17 | 8.07 µg |

10 µg in each milligram are 1%, so the value of Asia is the same as the one of the black hair from Japan.

### The white hairs

Gray hair is mostly a mix of white hairs and hairs with color, although a single hair can also lose its color little by little along its length ([Jo et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6029974/)).

| Data | Value | Source |
|---|---|---|
| People from 45 to 65 years old who have gray hair | 74%, with an average of 27% of the hair gray | [Panhard et al. 2012](https://doi.org/10.1111/j.1365-2133.2012.11095.x), with 4,192 people, as told by [CosmeticsDesign-Europe](https://www.cosmeticsdesign-europe.com/Article/2012/10/02/50-shades-of-grey-Not-quite-as-L-Oreal-study-finds-grey-hair-less-common-than-previously-thought) |
| People with at least half of the hair gray at 50 years old | 6% to 23%, depending on the origin and on the color of the hair | the same |
| When it usually begins | in the middle of the 30s in people of European origin, at the end of the 30s in those of Asian origin, and in the middle of the 40s in those of African origin | [Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/) |
| The order on the head | first the temples, then the top, and the nape last | [Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/), [Jo et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6029974/) |
| The other parts | the beard and the body usually later than the head, and the eyebrows and the eyelashes very slowly | [Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/) |

### The differences on the same head

- **From one hair to another.** In a study in England, with 200 people and a scale of nine shades, the hairs of a single person could go through four of them ([Porter and Fouweather 1975](https://library.scconline.org/v026n06/39)).
- **From the root to the tips.** The pigment can decrease little by little towards the tips ([Porter and Fouweather 1975](https://library.scconline.org/v026n06/43)). The light does this: after 192 hours under a lamp that imitates the sun, with moisture, the L of brown hair went from 21.2 to 28.6, and the one of red hair, from 22.0 to 25.0, in the Hunter scale ([Wolfram and Albrecht 1987](https://library.scconline.org/v038n03/36), Table II).
- **Between the hair and the beard.** A person with brown hair can have a red beard ([Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/)). No measurement of this difference was found, nor of the one between the hair and the eyebrows.

### What is still not known about the hair

- **How light blond hair is.** Its L* is about 47 in the people of Australia, and 59 to 86 in the locks of 1968 (calculated here from the luminosity). The instruments work in different ways, and it is not known which one is closer to what people see.
- **The measured colors outside Europe.** The measurements that can be used are almost all of people of European origin. The study with 2,057 people from 23 regions also measured the color, but only its abstract was read ([Lozano et al. 2017](https://pubmed.ncbi.nlm.nih.gov/27506896/)).
- **How much pheomelanin red hair has.** It is a third or a half of the melanin, depending on the study.
- **The color of each mix of the two pigments.** No study was found that measured both pigments and the color in the same hair, from black to blond and red. There are only models, such as the one that [Blender](https://www.blender.org/manual/en/render/shader_nodes/shader/hair_principled.html) uses to calculate the color of the hair from the melanin.
- **Whether the thickness changes the color.** In the study in Australia, thicker hair was darker ([Vaughn 2010](https://vuir.vu.edu.au/15540/)), but this does not show that one thing causes the other.

### The sources about the hair

| Source | Published in | What was read |
|---|---|---|
| [Adhikari et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6341102/) | Nature Communications | the main text and the supplement |
| [Arnaud and Boré 1981](https://library.scconline.org/v032n03/41) | Journal of the Society of Cosmetic Chemists | the abstract and the page of Table VII |
| [Blender](https://www.blender.org/manual/en/render/shader_nodes/shader/hair_principled.html) | its manual | the part about the melanin |
| [Borges 2001](https://collections.lib.utah.edu/dl_files/72/01/7201f61281aed155eb4ff88d43f95d448c3f53eb.pdf) | University of Utah, doctoral thesis | the parts about human hair |
| [CosmeticsDesign-Europe](https://www.cosmeticsdesign-europe.com/Article/2012/10/02/50-shades-of-grey-Not-quite-as-L-Oreal-study-finds-grey-hair-less-common-than-previously-thought) | a news site | the page |
| [Den Beste and Moyer 1968](https://library.scconline.org/v019n09/37) | Journal of the Society of Cosmetic Chemists | the main text |
| [Ito and Wakamatsu 2011](https://doi.org/10.1111/j.1468-3083.2011.04278.x) | Journal of the European Academy of Dermatology and Venereology | only the abstract |
| [Itou et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6696507/) | International Journal of Molecular Sciences | the main text |
| [Jo et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6029974/) | Annals of Dermatology | the main text |
| [Konica Minolta](https://sensing.konicaminolta.asia/?p=2416) | its page about the instrument of Vaughn 2010 | the description of the instrument |
| [Lasisi et al. 2016](https://www.amnh.org/content/download/410511/5944743/file/Lasisi%20-%202016%20-%20Quantifying%20variation%20in%20human%20scalp%20hair.pdf) | American Journal of Physical Anthropology | the main text |
| [Lozano et al. 2017](https://pubmed.ncbi.nlm.nih.gov/27506896/) | International Journal of Cosmetic Science | only the abstract |
| [MedlinePlus Genetics](https://medlineplus.gov/genetics/understanding/traits/haircolor) | its page for the public | the page |
| [Mengel-From et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2810292/) | BMC Genetics | the main text |
| [Norton 2019](https://www.ojp.gov/pdffiles1/nij/grants/252861.pdf) | National Institute of Justice, final report of a project | the parts about the hair |
| [Panhard et al. 2012](https://doi.org/10.1111/j.1365-2133.2012.11095.x) | British Journal of Dermatology | nothing: its values come from the news site above |
| [Porter and Fouweather 1975](https://library.scconline.org/v026n06/39) | Journal of the Society of Cosmetic Chemists | the parts about the color |
| [Tobin 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2938584/) | International Journal of Trichology | the main text |
| [US patent 6,437,863](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6437863) | United States Patent and Trademark Office | Table VI and the text about it |
| [Vaughn 2010](https://vuir.vu.edu.au/15540/) | Victoria University, doctoral thesis | chapters 3, 4, 5 and 8, without the figures |
| [Wikipedia](https://en.wikipedia.org/wiki/Black_hair) | a general site | the page |
| [Wolfram and Albrecht 1987](https://library.scconline.org/v038n03/36) | Journal of the Society of Cosmetic Chemists | the parts about the light |

Table I of Den Beste and Moyer 1968 was read on its own page. The other values were copied from the text by an automatic reader, so they should be checked in the source before an important use.

## Eyes

Sources checked on 2026-12-31 and 2027-01-01. The list at the end of this section says what was read of each one.

The color of the eyes is the color of the iris. What changes from one person to another is the melanin in the front of the iris, which has a thin layer at the surface and a thicker tissue behind it. This tissue also scatters the light. When there is little melanin, the scattered light makes the eye look blue, although there is no blue pigment ([Sturm and Larsson 2009](https://doi.org/10.1111/j.1755-148X.2009.00606.x)). The sources accept this explanation, but none of those that were read measured it in a human iris.

| What changes | How it changes the color | Confidence | Sources |
|---|---|---|---|
| **The amount of melanin** | From blue, with very little, to dark brown, with a lot | High | [Eagle 1988](https://pmc.ncbi.nlm.nih.gov/articles/PMC1298824/), [Prota et al. 1998](https://doi.org/10.1006/exer.1998.0518), [Li et al. 2026](https://doi.org/10.1177/11206721251407025) |
| **The depth of the melanin** | With the same amount, the iris is brown if most of it is at the surface, and dark gray if most of it is deeper | Medium: only a model shows it | [Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf) |
| **The ring around the pupil** | Many green and hazel eyes have a ring with more pigment, so what looks like one color from afar is often two | High: judged by eye, and measured in photographs | [Sturm and Larsson 2009](https://doi.org/10.1111/j.1755-148X.2009.00606.x), [Larsson et al. 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3155193/), [Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6) |
| **The type of melanin** | Green eyes are linked to pheomelanin, which is yellow to red. For the other colors, the studies disagree | Low | [Prota et al. 1998](https://doi.org/10.1006/exer.1998.0518), [Wakamatsu et al. 2008](https://doi.org/10.1111/j.1755-148X.2007.00415.x), [Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf) |

Two things do not seem to explain the color:

- **The number of pigment cells.** It is similar in blue, hazel and brown eyes: what changes is how much melanin each cell has. Confidence: medium, because the only evidence is the count of the cells under the microscope ([Eagle 1988](https://pmc.ncbi.nlm.nih.gov/articles/PMC1298824/), [Wilkerson et al. 1996](https://doi.org/10.1001/archopht.1996.01100130433014)).
- **The layer at the back of the iris.** It is very dark in almost everyone, whatever the color of the eyes. Confidence: medium, because the only measurement of its melanin that was found is of brown eyes ([Eagle 1988](https://pmc.ncbi.nlm.nih.gov/articles/PMC1298824/), [Li et al., preprint](https://www.researchsquare.com/article/rs-5379311/latest.pdf)).

### The most common colors

The [American Academy of Ophthalmology](https://www.aao.org/eye-health/tips-prevention/eye-color-unique-as-fingerprint) ranks brown first, with more than half of the world's population. Its page does not say where this number comes from, and a review of the studies found little data outside Europe ([Katsara and Nothnagel 2019](https://doi.org/10.1016/j.fsigen.2019.01.001)).

In a study in Canada, 1,450 people described the color of their own eyes ([Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6), Table 4-3):

| Origin of the people | People | Blue, green or gray | Hazel or light brown | Dark brown | Almost black |
|---|---|---|---|---|---|
| East Asia | 467 | 0% | 4.5% | 45.4% | 50.1% |
| South Asia | 364 | 1.6% | 8.2% | 51.9% | 38.2% |
| Europe | 619 | 56.9% | 23.1% | 19.1% | 1.0% |

### The amount of melanin

In the cells at the surface of the iris, the melanin is in grains, which were counted and measured with an electron microscope. Each value is from a single iris, and the first ones of the dark brown are from a small child. The irises with a condition that changes the pigment were left out ([Eagle 1988](https://pmc.ncbi.nlm.nih.gov/articles/PMC1298824/), Tables II and III):

| | Blue | Light brown (*tan*) | Brown | Dark brown |
|---|---|---|---|---|
| Grains in a thin section of each cell | 7.5 | 56 | not measured | 148.5 and 441 |
| Mean diameter of the grains | 106, 130 and 138 nm | 199, 300 and 265 nm | 287 and 350 nm | 430 and 440 nm |
| Area of melanin in the same section, compared with the blue iris | 1 | 9 | not measured | 54 and 168 |

[Imesch et al. 1996](https://pubmed.ncbi.nlm.nih.gov/8602783/) also found that the number of grains changes with the color, but not their size.

In living eyes, the melanin was measured with light, as a signal from 0 to 1, with no unit. The 88 people, in Japan, had brown eyes ([Li et al., preprint](https://www.researchsquare.com/article/rs-5379311/latest.pdf), Table 3):

| | Light brown | Medium brown | Dark brown |
|---|---|---|---|
| Melanin in the front of the iris | 0.16 ± 0.02 | 0.19 ± 0.03 | 0.26 ± 0.06 |
| Melanin in the layer at the back | 0.64 ± 0.01 | 0.64 ± 0.02 | 0.64 ± 0.02 |
| Color in CIELAB (L*, a*, b*) | 25.98, 25.46, 19.52 | 20.48, 22.66, 15.67 | 15.25, 19.30, 12.09 |

These colors come from photographs without a color chart, so they can be compared with each other, but not with those of other studies.

The difference between the darkest and the lightest irises depends on what is measured:

- **168 times**, in the cells of single irises, as in the first table.
- **About 9 times**, in the averages used by the model of [Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf), which are by level of pigmentation (calculated from its Table 2).
- **40% more**, in brown irises than in all the others, when the whole iris is measured, probably because the layer at the back is always dark ([Wielgus and Sarna 2005](https://doi.org/10.1111/j.1600-0749.2005.00268.x)).

### The depth of the melanin

No measurement of the depth by eye color was found. These values are from a model, which calculates how the light is absorbed and scattered inside the iris ([Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf)). Its images show what happens to the color when only the melanin changes: the thickness of the layers and the collagen are always the same. The colors were judged by eye, in its Figure 9, and the amounts go from the highest to the lowest of the table in [The type of melanin](#the-type-of-melanin):

| Part of the melanin that is at the surface | Colors, from the most melanin to the least |
|---|---|
| 20% | dark gray, dark gray, dark gray, blue, blue |
| 50% | brown, brown, brown, gray, blue |
| 80% | dark brown, brown, brown, gray, blue |

None of the images is green.

The light reflected by the model was compared with the light measured in three real irises. It stayed almost entirely inside the measured range in the two lighter ones, and slightly outside it in the darkest one.

### The ring around the pupil

All of these values were judged by eye:

| Data | Value | Source |
|---|---|---|
| Green or hazel eyes with the ring, among adolescent twins | 73.5% | [Sturm and Larsson 2009](https://doi.org/10.1111/j.1755-148X.2009.00606.x) |
| Green or hazel eyes with the ring, in a study with 2,693 people in Australia | 91% | [Larsson et al. 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3155193/) |
| People with the ring, among 1,303 patients of an eye doctor in Spain, with eyes of any color | 31.2% | [Boldu-Roig et al. 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12020957/) |

The first two are from the same group of researchers, and do not say how many green and hazel eyes there were. For them, many of these eyes may be blue with a brown ring. The first one also says that many rings were faint or incomplete, and hard to classify.

The difference of color between the part around the pupil and the rest of the iris was also measured, in the [study in Canada that used two cameras](#the-measured-colors) ([Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6), Table 3-2). It is a number called CIEDE2000, in which 1 is barely visible. The averages were calculated here:

| Origin of the people | First camera | Second camera |
|---|---|---|
| East Asia | 2.4 | 2.1 |
| South Asia | 2.9 | 2.4 |
| Europe | 8.4 | 7.1 |

So the ring is strong in light eyes, which are most of those from Europe, and weak in dark brown ones.

### The type of melanin

In the iris without the layer at the back, the melanin of green eyes was of the pheomelanin type, and that of eyes between green and blue was mostly eumelanin. Brown eyes did not fit in either of the two, and probably have a mix. Blue eyes always had very little melanin ([Prota et al. 1998](https://doi.org/10.1006/exer.1998.0518)).

For the model of [Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf), averages by level of pigmentation were calculated from those measurements (Table 2). The last row was calculated here:

| | High | Moderate | Low |
|---|---|---|---|
| Eumelanin | 1.008 mg/ml | 0.8138 mg/ml | 0.1201 mg/ml |
| Pheomelanin | 0.2674 mg/ml | 0.2054 mg/ml | 0.0194 mg/ml |
| Eumelanin for each part of pheomelanin | 3.8 | 4.0 | 6.2 |

Other studies found different proportions:

- In cells grown in the laboratory, there were 14.8 parts of eumelanin for each part of pheomelanin in those of dark brown eyes, and 1.3 in those of blue-green eyes ([Wakamatsu et al. 2008](https://doi.org/10.1111/j.1755-148X.2007.00415.x), as mentioned by [Peles et al. 2009](https://nemanich.physics.asu.edu/sites/default/files/2021-12/jp904138n.pdf)).
- In whole irises, pheomelanin was only a few percent of the melanin ([Wielgus and Sarna 2005](https://doi.org/10.1111/j.1600-0749.2005.00268.x)).

So it is not known whether lighter eyes have proportionally more or less pheomelanin. Two things may explain the difference: the cells make more pheomelanin while they grow in the laboratory, and the whole iris includes the layer at the back, which has almost only eumelanin ([Prota et al. 1998](https://doi.org/10.1006/exer.1998.0518)).

In photographs of 3,087 people in Europe, the parts of the iris with the color of each type were also separated. The area of one has almost no relation with the area of the other (r = -0.06), but they were separated by color, and not by chemistry ([Wollstein et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5327401/)).

### The measured colors

| Data | Value | Source |
|---|---|---|
| Color of 106 brown, blue and green irises, measured in Spain with a calibrated camera and controlled light, in CIELAB: average, and minimum to maximum | L* 27.57 (10.88 to 47.64), a* 6.33 (-6.43 to 23.65), b* 14.97 (-5.47 to 29.76) | [Herrera et al. 2008](https://core.ac.uk/download/41765109.pdf) |
| Color of the irises of 205 people with European, South Asian and East Asian ancestry, measured in Canada in photographs checked with a color chart, in CIELAB: minimum to maximum | European: L* 17.63 to 67.08, a* -6.56 to 25.52, b* -14.34 to 37.62. South Asian: L* 10.18 to 44.31, a* -2.86 to 25.42, b* 0.32 to 31.36. East Asian: L* 10.96 to 40.92, a* -2.67 to 24.42, b* 5.73 to 11.12 | [Edwards et al. 2012](https://doi.org/10.1002/ajpa.21637) |
| How dark the eyes of 468 people in Ireland, Poland, Italy and Portugal are, as a number taken from photographs: median of those who called their eyes blue, green, hazel and brown | 0.69, 1.55, 2.07 and 2.25 | [Candille et al. 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3485197/) |
| Relation of the name of the eye color with how light and how saturated the measured color is, in people of five countries of Latin America | strong with how light it is (r = -0.78), almost none with how saturated it is (r = -0.08) | [Adhikari et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6341102/) |
| How many numbers are needed to describe the light reflected by 100 irises | three describe 99.21% of the differences between them | [Vilaseca et al. 2008](https://www.cd6.upc.edu/content/cd6_upload/contribucions/201103091349153846794514d77774be51ab.pdf) |
| How many numbers are needed to describe the average color of 5,513 irises, in five countries of Latin America | two describe 99.5% of the differences between them | [Adhikari et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6341102/) |

In the study of Candille et al. 2012, most eyes are close to blue or to brown, and green and hazel are in between.

The study of Edwards et al. 2012 also says where each color is. In CIELAB, L* is how light the color is, a* goes from green (negative) to red (positive), and b* goes from blue (negative) to yellow (positive):

| | L* | a* | b* |
|---|---|---|---|
| Blue | very high | negative | negative |
| Green | high | negative | close to 0 |
| Brown | low | positive | positive |

Only a small square in the outer part of each iris was measured, which leaves out the ring around the pupil.

Two other studies used the same model of camera, and measured a slice of each iris, from the pupil to the edge. These are the averages:

| Origin of the people | People | L* | a* | b* |
|---|---|---|---|---|
| East Asia | 116 and 352 | 27.0 and 21.9 | 13.7 and 12.8 | 8.2 and 7.2 |
| South Asia | 188 and 172 | 29.8 and 25.3 | 13.8 and 13.7 | 8.6 and 7.9 |
| Europe | 235 and 385 | 43.7 and 37.5 | 3.1 and 1.5 | 4.1 and 1.2 |
| African Americans | not said | 8.54 | 3.37 | 2.26 |
| Hispanics in the United States | not said | 18.46 | 6.06 | 6.45 |

The first three are from a study in Canada ([Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6)), and the origin is the one of all the grandparents. The camera was replaced during the study, so each cell has two values, and the photographs of the second camera are darker. The averages were calculated here, from those by country in its Table 3-2. The last two are from a study in the United States ([Norton 2019](https://www.ojp.gov/pdffiles1/nij/grants/252861.pdf)), whose light may not be the same.

The study in Canada also has a chart with the color of each iris of the second camera, which are 909 (Figure 3-1). They form an arc: from blue to light brown, and from there to dark brown. L* goes from 14.24 to 53.00, a* from -7.73 to 21.60 and b* from -18.48 to 22.10.

In the two studies in Canada, L*, a* and b* use the light of a flash (D55) as the reference, and not the one of the screens (D65). To show these colors on a screen, the conversion has to use D55.

### The eyes with almost no melanin

Little or no melanin is made by about 1 in 17,000 people ([Grønskov et al. 2007](https://pmc.ncbi.nlm.nih.gov/articles/PMC2211462/)). No measurement of the color of their eyes was found, only descriptions:

| Data | Source |
|---|---|
| No melanin at all gives colors between light blue and almost pink, and an iris that lets the light through | [Grønskov et al. 2007](https://pmc.ncbi.nlm.nih.gov/articles/PMC2211462/) |
| A small amount of melanin brings other colors, such as gray, green and brown | [Grønskov et al. 2007](https://pmc.ncbi.nlm.nih.gov/articles/PMC2211462/) |
| Blue was the color of 62.0% of 92 people studied in Denmark, and 80.2% had irises that let some light through | [Kessel et al. 2021](https://doi.org/10.1080/13816810.2021.1881979) |
| Blue also comes first for NOAH, an association of these people. Reddish and violet eyes are an effect of the light, which shows the blood vessels at the back of the eye | [NOAH 2020](https://albinism.org/wp-content/uploads/2020/01/NOAH-What-is-Albinism_2020_low-res.pdf) |

### What is still not known

- **The weight of the melanin in each eye color.** The studies that measured it are not free, and only their abstracts were read.
- **The average color of each eye color.** No study was found that measured blue, green, hazel, gray, amber and brown eyes separately, with the same instrument and light. The closest one is [the chart of 909 irises](#the-measured-colors), which shows the color of each iris, but not what it is called.
- **Gray and amber eyes.** Gray is often explained by more collagen in the tissue, but without data ([Sturm and Larsson 2009](https://doi.org/10.1111/j.1755-148X.2009.00606.x)). In the model above, it appears without any change in the collagen. Nothing was found about what makes eyes amber.
- **How much the scattering of light changes from one person to another.** No measurement in human irises was found, so the [`Scattering`](Notation.md#eyes) of the notation describes a look, and not a measured amount.
- **Lipofuscin, or lipochrome**, the yellow pigment that is often mentioned for green, hazel and amber eyes. No proof was found that it colors healthy irises, and the authors of the model did not find any either ([Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf)).
- **Blood.** In light irises, it leaves a mark on the reflected light ([Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf)). It can be seen in [the eyes with almost no melanin](#the-eyes-with-almost-no-melanin), but how much it changes the color of the others is not known.
- **The eyes of Africa.** The only average that was found is of African Americans, and the light of its photographs may not be the same as in the other studies ([Norton 2019](https://www.ojp.gov/pdffiles1/nij/grants/252861.pdf)).

### The sources

| Source | Published in | What was read |
|---|---|---|
| [Adhikari et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6341102/) | Nature Communications | the main text and the supplement |
| [American Academy of Ophthalmology](https://www.aao.org/eye-health/tips-prevention/eye-color-unique-as-fingerprint) | its page for the public | the page |
| [Boldu-Roig et al. 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12020957/) | Investigative Ophthalmology & Visual Science | the main text |
| [Candille et al. 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3485197/) | PLoS ONE | the main text |
| [Eagle 1988](https://pmc.ncbi.nlm.nih.gov/articles/PMC1298824/) | Transactions of the American Ophthalmological Society | the parts about healthy irises |
| [Edwards et al. 2012](https://doi.org/10.1002/ajpa.21637) | American Journal of Physical Anthropology | the main text |
| [Edwards 2016](https://utoronto.scholaris.ca/items/e442b2c6-933e-48ef-af0a-8caa6db6e9e6) | University of Toronto, doctoral thesis | the parts about color of chapters 2, 3 and 4 |
| [Grønskov et al. 2007](https://pmc.ncbi.nlm.nih.gov/articles/PMC2211462/) | Orphanet Journal of Rare Diseases | the parts about the eyes |
| [Herrera et al. 2008](https://core.ac.uk/download/41765109.pdf) | Workshop on Colorimetry and Color Imaging | the main text |
| [Imesch et al. 1996](https://pubmed.ncbi.nlm.nih.gov/8602783/) | Archives of Ophthalmology | only the abstract |
| [Katsara and Nothnagel 2019](https://doi.org/10.1016/j.fsigen.2019.01.001) | Forensic Science International: Genetics | only the abstract |
| [Kessel et al. 2021](https://doi.org/10.1080/13816810.2021.1881979) | Ophthalmic Genetics | only the abstract |
| [Lam and Baranoski 2006](http://www.npsg.uwaterloo.ca/resources/docs/eg06.pdf) | Computer Graphics Forum | the main text |
| [Larsson et al. 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3155193/) | American Journal of Human Genetics | the main text |
| [Li et al. 2026](https://doi.org/10.1177/11206721251407025) | European Journal of Ophthalmology | only the abstract, and the main text of its [preprint](https://www.researchsquare.com/article/rs-5379311/latest.pdf) |
| [NOAH 2020](https://albinism.org/wp-content/uploads/2020/01/NOAH-What-is-Albinism_2020_low-res.pdf) | its document for the public | the parts about the eyes |
| [Norton 2019](https://www.ojp.gov/pdffiles1/nij/grants/252861.pdf) | National Institute of Justice, final report of a project | the parts about the iris |
| [Peles et al. 2009](https://nemanich.physics.asu.edu/sites/default/files/2021-12/jp904138n.pdf) | Journal of Physical Chemistry B | the main text |
| [Prota et al. 1998](https://doi.org/10.1006/exer.1998.0518) | Experimental Eye Research | only the abstract |
| [Sturm and Larsson 2009](https://doi.org/10.1111/j.1755-148X.2009.00606.x) | Pigment Cell & Melanoma Research | the main text |
| [Vilaseca et al. 2008](https://www.cd6.upc.edu/content/cd6_upload/contribucions/201103091349153846794514d77774be51ab.pdf) | Applied Optics | the main text |
| [Wakamatsu et al. 2008](https://doi.org/10.1111/j.1755-148X.2007.00415.x) | Pigment Cell & Melanoma Research | only the abstract |
| [Wielgus and Sarna 2005](https://doi.org/10.1111/j.1600-0749.2005.00268.x) | Pigment Cell Research | only the abstract |
| [Wilkerson et al. 1996](https://doi.org/10.1001/archopht.1996.01100130433014) | Archives of Ophthalmology | only the abstract |
| [Wollstein et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5327401/) | Scientific Reports | the main text |

The tables of Eagle 1988, Lam and Baranoski 2006 and Edwards 2016 were seen on their own pages. The other values were copied from the text of the pages by an automatic reader, so they should be checked in the source before an important use.

## Gender

Sources checked on 2026-12-30.

| Data | Value | Source |
|---|---|---|
| Adam's apple measured in 79 adults, in a study of 2021 | 56% of the men had one, up to 9.4 mm; 22% of the women had one, up to 1.24 mm | [Plastic and Reconstructive Surgery](https://pubmed.ncbi.nlm.nih.gov/33761516/) |
| People who saw a man in the average of 24 profiles of men and 24 of women, in a study of 2007 | 72% | [Journal of Vision](https://jov.arvojournals.org/article.aspx?articleid=2193028), [as told by its author](https://www.psychologytoday.com/ca/blog/illusions-delusions-and-reality/202202/illusory-faces-tend-be-perceived-male) |
| Waist in relation to the hips, in 4,803 recruits of the US Army | 89% in the men and 72% in the women | [Proceedings of the Royal Society B](https://pmc.ncbi.nlm.nih.gov/articles/PMC3497247) |
| Answers "man" for bodies with a waist of 74% of the hips, in the same study, of 2012 | 85% | [Proceedings of the Royal Society B](https://pmc.ncbi.nlm.nih.gov/articles/PMC3497247) |
| Answers "man" for pictures with half of the features of each gender, in a study of 2022 | 58% to 60% | [Scientific Reports](https://www.nature.com/articles/s41598-022-12411-1.pdf) |

Because of these studies, the notation says that a mix of the woman and the man tends to look like a man. In the last one, the face also weighed as much as the breasts on bodies without clothes, and it was the strongest sign on bodies covered by clothes.
