Welcome to the I<sup>2</sup>SL Onboarding Lessons! Here we'll walk you through some valuable tools and lab standards you will need to be familiar with for your research.


🚀 [Lesson 1: Git](https://github.com/I2SL/Onboarding/wiki/Lesson-1:-Git)

✏️ [Lesson 2: Documentation](https://github.com/I2SL/Onboarding/wiki/Lesson-2:-Documentation)

💻 [Lesson 3: I2SL Computing Cluster](https://github.com/I2SL/Onboarding/wiki/Lesson-3:-I2SL-Computing-Cluster)

Once you're done with these lessons you can add your member profile to the lab's webpage by doing the following.
1. Clone the [I2SL-Webpage repository](https://github.com/I2SL/I2SL-Website)
2. Add a headshot of yourself in 'images/headshots/' with the filename '\<firstname\>-\<lastname\>.jpg'
3. Go to the '_members/' directory
4. Create a new markdown file called '\<firstname\>-\<lastname\>.md' with the following structure

```
---
name: <Firstname> <Lastname>
image: images/headshots/<firstname>-<lastname>.jpg
description: [Professor, Researcher, Coordinator]    <--- pick one
role: [pi, admin, postdoc, phd, masters, undergrad]  <-- pick one
status: [current, former]                <--- pick one
links:
  github: your_github_username
  email: your_email@example.edu
  orcid: ####-####-####-####
---

Your bio goes here!
```


Sample:
```
name: John Doe
image: images/headshots/john-doe.jpg
description: Researcher
role: masters
status: current
links:
  github: JohnDoe
  email: johndoe@somewhere.edu
  orcid: 0000-0000-0000-0000
---
I am as basic as they come. 
```
