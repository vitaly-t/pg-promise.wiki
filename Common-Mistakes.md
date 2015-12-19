Just before Christmas 2015 I took time to go over some 100+ projects on GitHub that use pg-promise.

Based on what I saw, I have compiled a list of the most common mistakes developers make when using this library. I surely hope this list will help somebody understand this library better and avoid making such mistakes in the future.

Happy coding into 2016 everyone! :)

---

#### From callbacks, into promises, back into callbacks

I know it can be challenging to break away from the callback pattern but promises do make it worthwhile, turning your otherwise unreadable nested callbacks into a nice, streamlined logic that anyone can read and understand. And if you haven't invested enough time into understanding promises better, switching to pg-promise is really a good time to do that.

Unfortunately, I see a lot of examples where people convert promise results back into callbacks, effectively taking the perfect result-processing pattern and crippling it back where it came from - the callbacks nightmare.

