# Intro

As someone who is not a professional game developer, I have always been curious about different concepts and enjoy exploring topics that are not directly related to my daily routine. 

Throughout my career, I have often found myself working on small game projects that allow me to practice and learn various problem-solving techniques.

While I may not always finish and polish the games I work on, I have found that there is a wealth of knowledge to be gained from the process, even if the game remains incomplete. These projects have exposed me to a range of interesting challenges, including geometric calculations of polygons, state machines, sorting algorithms, rendering techniques (such as z-buffering), entity modeling, file and database manipulation, and working with various graphic libraries (such as XNA, OpenGL, OpenGL ES, GL, WebGL, SDL, SFML, etc.).

What I find even more fascinating is the realization that game programming concepts have applications beyond game development itself. They can intersect with areas such as robotics and self-driving technologies.

# The story behind

A few years ago, Yandex organized a contest called [Robots Couriers](https://contest.yandex.ru/contest/28643/problems) with an enticing prize: a ticket to a [closed self-driving conference for professionals](https://taxi.yandex.ru/action/ysdm). The contest resembled a game, with participants tasked with finding optimal routes on a map and optimizing delivery using robotic couriers.

As I delved into the topic, I discovered that despite route finding being a solved problem, it continued to be of interest to the professional game development community. Between 2010 and 2020, engineers [made significant optimizations to the A* algorithm](https://www.gdcvault.com/play/1022094/JPS-Over-100x-Faster-than), particularly beneficial for AAA games with massive maps. Reading [articles and research papers](https://lucho1.github.io/JumpPointSearch/) on these optimizations was an exciting experience.

Furthermore, the contest requirements were designed to enable easy assessment of program outputs by the contest's testing system. As a result, there was little emphasis on visualization.

I found it intriguing to explore this field and develop a small application that uses well-known graph algorithms to find routes on a grid map. To visualize my findings, I employed the SFML graphics library.

# Goal

This project builds upon one of my previous endeavors, where I demonstrated that four well-known path-finding algorithms (BFS, DFS, Dijkstra's, and A*) are not fundamentally different and can be implemented in a universal way. However, it was challenging to showcase significant performance differences among these algorithms in that project.

In this article, I aim to use improved test data and design something visually exciting. While the Yandex Contest task mentioned earlier aligns well with my goals, I will not solve their specific problem here since it heavily relies on their test system, which is currently unavailable.

Instead, I will extract general ideas for input parameters from that contest and create my own implementation.

# Imaginary world

Imagine a technically advanced and innovative city where the future has arrived long ago. In this city, the majority of orders are delivered by courier robots, and it has become a rarity for a person to deliver an order from a cafe. In this task, we invite you to participate in finding optimal routes to deliver orders efficiently.

Let's envision the city as an N × N map. For simplicity, we assume that each robot occupies exactly one cell, and each cell can either be passable or not for the robots. In one step, a robot can move in any of the four cardinal directions (up, down, left, or right) if the target cell is free.

And I'm ignoring the rest of orginial task:
~~At the beginning of the test, you need to output the number of robots you want to use to deliver orders and their initial coordinates. The construction of each robot will cost Costc rubles.~~

~~Next, T iterations of the simulation will be performed. One iteration represents one virtual minute and consists of 60 seconds. At each iteration, your program will be given the number of new orders, and in response, the program should tell you what actions each robot performs (60 actions per robot).~~

~~For each successfully delivered order, you will receive max(0, MaxTips - DeliveryTime) dollars in tips, where MaxTips is the maximum number of tips for one order, and DeliveryTime is the time from the moment the order appeared to its delivery in seconds.~~

~~The total number of points that you earn in one test is calculated by the formula TotalTips - R × Costc, where TotalTips is the total number of tips earned, R is the number of robots used, Costc is the cost of building one robot. The Costc and MaxTips values are set in each test. If you earned less tips than you spent on making robots, your total points will be 0. You will also receive 0 points for the test if you perform any incorrect action.~~

## Input

The program uses standard input to read the parameters. This approach allows us to specify test data of various complexities using input files. 

The first line of input contains three natural numbers: N (the size of the city map), MaxTips (the maximum number of tips per order), and Costc (the cost of building one robot). I ignore both MaxTips and Costc parameters for my first implementation and maybe will consider that in future.

Following that, each of the next N lines contains N characters representing the city map. Each string can consist of two types of characters:

- '#' - indicates a cell occupied by an obstacle.
- '.' - indicates a free space.

Next, you will be provided with two natural numbers: T and D (T ≤ 100,000, D ≤ 10,000,000). T represents the number of interaction iterations, and D represents the total number of orders.

## Output

Your task is to visualize the map and the optimal routes using the SFML graphics library.


![1](https://github.com/optiklab/optiklab.github.io/blob/master/img/yandex-rover/picture_0.jpg)


![2](https://github.com/optiklab/optiklab.github.io/blob/master/img/yandex-rover/picture_1.jpg)

![3](https://github.com/optiklab/optiklab.github.io/blob/master/img/yandex-rover/picture_2.jpg)

![4](https://github.com/optiklab/optiklab.github.io/blob/master/img/yandex-rover/picture_3.jpg)


![5](https://github.com/optiklab/optiklab.github.io/blob/master/img/yandex-rover/picture_4.jpg)

# Links

1. [JPS+: Over 100x Faster than A* by Steve Rabin](https://www.gdcvault.com/play/1022094/JPS-Over-100x-Faster-than)
2. [A* Optimizations and Improvements by Lucho Suaya](https://lucho1.github.io/JumpPointSearch/)
