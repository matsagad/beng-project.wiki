## drawing models ✍️

My promoter models are continuous-time Markov chains. In the study, each state can either be active or inactive. As things tend to get complicated quickly, it's always a good idea to keep diagrams simple and easy to digest. For projects in the past, I've incoporated many of [sukinapan](https://lospec.com/sukinapan)'s color palettes. For this occasion, their [marumaru gum](https://lospec.com/palette-list/marumaru-gum) palette fits the bill.

<p align="center">
  <img src="https://user-images.githubusercontent.com/68062785/223200388-55effcc7-a3e4-4439-ae22-a6ca41faaa81.png" height=200px/>
</p>

### the good and bad
Once the code was set up, drawing arbitrary models became just as easy as calling their `visualise` method. So, after letting a genetic algorithm search for good models, we can swiftly rummage through what it's found and marvel at their structure.

It's no surprise: if we up the edges, the legibility drops. For medium sized models, we can make do without the label background. For rather large models, it's good to avoid labels entirely. Occasionally, I also opt for a background coming from the palette to complete the _immersion_.

<p align="center">
  <img src="https://user-images.githubusercontent.com/68062785/223203645-95e63b96-e164-49aa-80ec-c01503198cf0.png" height=300px/>
  <img src="https://user-images.githubusercontent.com/68062785/223203089-e86d5e30-fc41-4a6f-9507-4266cc432a56.png" height=300px/>
  <img src="https://user-images.githubusercontent.com/68062785/223203663-5bf8ae48-40e0-4e78-b3e3-5af055c97e7c.png" height=300px/>
</p>

### many models
Drawing model silhouttes is as easy as removing labels and shrinking them down. It's a good idea to do this for presenting many models all at once and when their architecture, not rate parameters, is the primary concern.

<p align="center">
  <img src="https://user-images.githubusercontent.com/68062785/223209339-d6fba818-0dc3-4a17-9e47-d9ed03270f00.png"/>
</p>

### my first attempt
...was pretty _ugly_ - but a good start all things considered.

<p align="center">
  <img src="https://user-images.githubusercontent.com/68062785/223194448-4b2b7ac3-ea75-4e0c-b253-feb4e735a0a0.png" height=200px/>
</p>

Look, if you're ever having a bad time - channeling the pain that is this model - know, at the very least, that _it was loved_.