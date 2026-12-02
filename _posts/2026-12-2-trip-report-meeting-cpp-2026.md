---
layout: post
title: "Trip report: Meeting C++ 2026"
date: 2026-12-2
category: books
tags: [cpp, conference, meetingcpp, tripreport]
excerpt_separator: <!--more-->
---
Once again, I had the honour of attending and speaking at Meeting C++ in Berlin, probably the last C++ conference of the year.

This edition was special for at least two reasons - though personally, I could definitely add two more.

First, the conference was pushed back a couple of weeks, so we were in Berlin for the first weekend of Advent. The Christmas markets were magical, and I even found plenty of Hungarian food stalls!

Second, something neither the organizers nor anyone else could have known when Meeting C++ was scheduled: it would come right after a **crucial** committee meeting in Brazil. If you're reading this trip report, there's a fair chance you already know that the C++26 DIS ballot failed about a month ago, and the committee had to find a way forward.

The draft - contracts in particular - was amended, and people at the conference seemed quite optimistic. That said, the convener, Guy Davidson, also shared how close C++26 came to simply being cancelled. Let's hope the next ballot succeeds.

Now, let's talk about the C++ conference with arguably the best catering: 300 attendees, 4 hybrid tracks and 1 fully online track, with 55 talks overall.

## Favourite talks

Here are my favourite talks, in chronological order.

### [C++ Trap Quiz by Nico Josuttis](https://meetingcpp.com/mcpp/schedule/talkview.php?th=35b893a51e156d6d7b0c002803627ebfb69bf818)

Nico is a great educator and a good entertainer, and this session showed both sides. He brought code snippets on six different topics and, for each one, asked the audience:

- Does it compile?
- If it does, is the output well-defined?
- What is the output?
- Is that true for all language versions?

For reasons you'd probably agree with, I'm not going to give away all his examples. But there is one I want to share because I learned something from it: what Nico calls *the filter view fiasco*.

Here is a simplified version of his example:

```cpp
// https://godbolt.org/z/M7KK8Wh5x

std::vector<std::string> coll{"one", "two", "three", "four"};

auto notEmpty = [](const auto& s) { return !s.empty(); };
auto moved = coll | std::views::filter(notEmpty)
                  | std::views::reverse
                  | std::views::as_rvalue
                  | std::ranges::to<std::vector>();
// moved: ["four", "two"]
// coll:  ["one", "", "three", ""]
```

You'd expect all four strings to be moved, but only every second one is. A reverse iterator dereferences by decrementing a copy of the underlying iterator, so it walks backwards twice per element, so the filter's predicate is re-evaluated over elements that were already moved. Those elements are now empty, so the filter skips them, and the iteration jumps one element too far each time.

The rule is that you must not modify elements through a `filter_view` in a way that changes the predicate's result. Doing so is undefined behaviour.

Nico has been calling out this behaviour for years, yet it hasn't changed. Fixing it would break existing code, so backwards compatibility wins once again. And backwards compatibility isn't always that great.

### [Not-so-trivial relocation in C++ by Giuseppe D'Angelo](https://meetingcpp.com/mcpp/schedule/talkview.php?th=03707c97315e4cf0ce2005f36126edb6b61465d0)

I think Giuseppe got one of the toughest slots of Meeting C++ 2026: the main stage at 9 am on a Saturday. And he completely nailed it with his energetic, engaging style.

He talked about a seemingly simple idea: (trivial) relocation. Moving bytes around is simple, it offers huge performance benefits, and many libraries already do it. Standardizing it is anything but trivial.

> Relocation is a move construction into new storage combined with the destruction of the source.
> Trivial relocation is the same idea, but it should be equivalent to copying the bytes.

The problem is that the latter is not legal C++. Bytes are not objects. The abstract machine reasons in terms of lifetimes, not bytes. Now that I think about it again, it reminds me of the old teleportation debate: if we scanned a body and rebuilt it cell by cell somewhere else, would it still be the same person? But I digress.

Giuseppe went deep into the different issues, the various attempts at standardization and the possible future directions.

The talk was great, and I like the idea of having relocation standardized, but a new primitive operation spelled `&&&` - yes, that's three ampersands - seems frightening!

Let's see where this goes!

### [How Sanitizers Work by Anders Schau Knatten](https://meetingcpp.com/mcpp/schedule/talkview.php?th=dd28e3c72d0ad5192fe70d624210aec8a2ca44ba)

I hesitated a bit about going to Anders' talk, as there was strong competition in that slot, but I think I made the right choice.

The talk was categorized as beginner-level, but based on the description, I sensed it had more depth than that, and rightly so. Anders didn't only cover what sanitizers are out there and what kinds of issues they catch, he also explained how they work under the hood.

He showed how sanitizers track memory with the help of *shadow memory* and how they detect potential data races with *shadow states*. He also covered the price you pay for using sanitizers, what happens when you link uninstrumented libraries, and which sanitizers might trick you with false negatives.

If you want a deeper understanding of sanitizers, definitely check out the recording!

## Favourite ideas

Here are my favourite ideas, again in chronological order.

### A culture of appreciation (Mateusz Pusz)

I must admit that I missed the first part of Mateusz's talk, [Why Great C++ Libraries Fail (And How to Fix That)](https://meetingcpp.com/mcpp/schedule/talkview.php?th=7478d33323476961fe3019d9911c924b5dfba771), but I liked the rest of it so much that I even referenced it in my own talk later that day.

So why did I like Mateusz's talk?

He talked a lot about how you can make your users' lives easier by providing better documentation and tools to try out your library, or eventually, to report bugs. In short, how to make your library social.

But there was one thing that really caught my attention.

He emphasized some of the human factors that matter for the long-term maintenance of a library. And let's face it, those factors matter way beyond libraries.

Mateusz talked about a culture of appreciation, because, after all, open source libraries run on human motivation.

Saying thank you and calling out contributions in different places sounds easy, right? Yet how many of us have worked on projects, paid or unpaid, where nobody ever said thank you, not even when we left after years of work?

You might be a developer or a manager, but first and foremost, you're a human being.

### There is no universal typical (Kate Gregory)

Over the years, I've seen many great technical and non-technical presentations by Kate Gregory, both in person and online. [*Brains and Belonging*](https://meetingcpp.com/mcpp/schedule/talkview.php?th=52293dcd849b272a3e84b84476ff969421cddb15) was a thought-provoking talk, though I must admit I don't really see why it would be a better fit for a developer conference than for any other kind of conference. Nevertheless, its depth and Kate's style made it both interesting and easy to listen to.

One of her points - which I definitely agree with - is that there is no such thing as universally typical. What's typical changes over time and from culture to culture, and it might also depend on your gender, education level or social class. As a consequence, two wildly different reactions to the same situation might both be typical in completely different environments.

So we can safely say that typical is a social construct, and sometimes you cannot even measure it. Okay, typically one has five fingers on a hand, but as Kate poignantly asked, *"How much autism do you have?"* We cannot measure everything - and that's probably hard to accept as an engineer.

Personally, I think the expression *"social construct"* often has a negative connotation, and its importance is a bit downplayed. Yes, we don't have to be typical. But how much we can succeed in a society also depends on how much we can adapt, and, as Kate said, on how much we can find our people and belong.

![Kate Gregory at Meeting C++ 2026]({{ site.baseurl }}/assets/img/kate-gregory-at-meeting-cpp-2026.jpg "Kate Gregory at Meeting C++ 2026")

It was a nice talk with many things to think about back home.

### Logging in a `constexpr` function (Andreas Fertig)

`constexpr` has gone through a long evolution since it was introduced in C++11. In the beginning, it was limited to basically one-line functions, but the boundaries have been pushed further with each standard.

But have you ever thought about logging from a `constexpr` function?

You might ask why you would ever log to the standard output or to a file at compile time. But `constexpr` functions are not guaranteed to run at compile time. They can also run at runtime, and then you might want to log.

Since C++20, we don't have to choose between `constexpr` and logging. We can write a `constexpr` logging function that only logs when it's not constant-evaluated. (*The code is based on Andreas' slide. I think that's better than a photo taken by me.*)

```cpp
// usage examples: https://godbolt.org/z/ejP36nf9b

#include <iostream>
#include <string_view>
#include <type_traits>

constexpr void Log(std::string_view msg) {
  if (not std::is_constant_evaluated()) { std::cout << msg << '\n'; }
}

constexpr int Div(int dividend, int divisor) {
  if (divisor == 0) {
    Log("Division by zero");
    return 0;
  }
  return dividend / divisor;
}
```

What a neat idea! But we should also remind ourselves that having multiple paths - with different behaviour at compile time and at runtime - in a `constexpr` function can make testing way more difficult.

## Three talks I wanted to go to...

... but couldn't because of scheduling conflicts. I can't wait for the recordings.

[Using Type Erasure to Extend APIs You Don't Own](https://meetingcpp.com/mcpp/schedule/talkview.php?th=74e2c39d32e7bfefbbced3746cf8963f22f84cf6) by Jan Wilczek. I'm interested in type erasure and I know Jan is a good presenter, but the competition was strong and I made another choice.

[AI in the C++ Classroom: Exploring Student Attitudes and Use](https://meetingcpp.com/mcpp/schedule/talkview.php?th=78ca19d29cfbe46a4662877f2456b6f8a1958761) by Amir Kirsh. I'm interested both in education and in how AI is changing our field. But it was right before my own AI talk, and I thought it would distract me too much.

[On Reading Source Code](https://meetingcpp.com/mcpp/schedule/talkview.php?th=d78e78e1d41012e1115b85e773734d21e0f50773) by Patrice Roy. It's an important topic, Patrice is a great teacher, and as I'm joining a new team, it couldn't be more timely. But it was on the online track, so I decided to catch up on it later.

## My talks

I had busy days at Meeting C++. In fact, it all started the night before the conference, when I gave a talk at the Berlin C++ Meetup - something the organizers and I had been planning since ACCU on Sea earlier this year.

I also kicked off Meeting C++ itself by giving an interview to Jesper about AI, my books and my blog. I can't wait to appear on [*The Curious Developer*](https://www.youtube.com/@CurDev/videos).

Speaking of AI... one of my talks was about it.

### [The Death of Flow? How AI Changed Programming - and How to Get Joy Back](https://meetingcpp.com/mcpp/schedule/talkview.php?th=c4c040f03b8c0f3525af5aeb03597f2bd350369b)

I was honoured and humbled to see the room almost full. There were about a hundred people in there, with no more than a handful of empty seats.

![Me at Meeting C++ 2026]({{ site.baseurl }}/assets/img/me-at-meeting-cpp-2026.jpeg "Me at Meeting C++ 2026")

I'm just a regular developer with no authority whatsoever in the space of AI, so that can only mean one thing: people see similar problems and struggle with the same question. When the typing gets automated, what still gives us joy?

For once, it was good to have the last slot of the day. Even though I had left plenty of time for discussion, we stayed long after the end, talking about how seniors can stay productive in the long run and how fresh grads and juniors can gain the experience they need to become seniors. All this while still finding meaning and joy in our daily work.

A tough nut to crack, but not an impossible one. We have to keep the discussion going.

### [The Clocks of C++: Knowing When (and Why) to Use Each One](https://meetingcpp.com/mcpp/schedule/talkview.php?th=69295397cb40a14e50468d5660cd059ff1f4420c)

My second talk was on clocks and time handling. We rarely think about how many different clocks we have at our disposal - until we pick the wrong one or try to match timestamps across systems.

The talk seemed to be well received, yet I'm often a bit anxious about whether it's enough. I find the topic very useful, though, and some experienced speakers reassured me that it's indeed a good one. People coming up to me afterwards reassure me too: I'm not alone with the problems of time handling, and many are surprised by how many different clocks we can use.

I must also mention that someone came up to me to thank me for a [talk on code reviews](https://www.youtube.com/watch?v=ahpbfpb-Yqc) I gave last year. They had always taken criticism too personally, so code reviews never really worked for them, but that's changing now. These are the moments that make speaking worth it.

### Personal impressions

I liked that the conference took place at the end of November. Partly because it fits my family's schedule better than the beginning of the month, and partly because I could visit the Christmas markets over the weekend.

It was nice to see considerably more people at the conference than last year, and the organizers also put more social activities in place.

On the first evening, there was a speakers' dinner. I really enjoyed the calm atmosphere, and it was an honour to learn more about what's happening with C++26 from people who had been in the room.

On the second evening, there was a social event with some nice currywurst, German beer, wine and other drinks. As an after-party, I even ended up at a rooftop bar I had wanted to visit for years.

Even without these events, Meeting C++ is a great place to learn from each other and make new connections, but I think they make it even better - and take it from an introvert.

Yes, an introvert. I brought a few copies of my [C++ interview book](https://leanpub.com/cppinterviewbook) with me, but it felt a bit strange to hand them out at the end of my talks. Nevertheless, some natural opportunities came up, and I think [people appreciated it](https://lnkd.in/p/ezvGYaTC).

## Conclusion

I had a couple of wonderful days in Berlin. Even though this time I didn't stay at the conference hotel but next to Alexanderplatz, I feel like I spent less time exploring the city. But that's alright, that's not what I came for - and I still visited some new places on Sunday.

The talks were excellent, and the value of meeting old friends and making new ones can never be overemphasized. In fact, the amount of love and appreciation I got from members of our community was immense. I have to say, the love and appreciation I get at C++ conferences go beyond what I get anywhere else apart from my family, and definitely beyond what I could have ever imagined.

Thanks for the great conference!

{% include connect-deeper.html %}