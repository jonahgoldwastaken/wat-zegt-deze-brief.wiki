## Learning goals

### Technology
- Building a scalable app with reusable components
- Using the Svelte framework properly
- Using SvelteKit to build progressively enhanced web applications
- Using TypeScript to increase development productivity and error prevention
- Working with Supabase (database, authentication, real-time data)

### Collaboration
- Dividing workload between multiple team members
- Having good and efficient communication with the whole team
- Picking up or dropping tasks once the workload becomes too steep
- Asking others for help instead of being stuck for hours

## Week 1
We started this week off with a kickoff from Tessa (the client). She explained to us what she was expecting and what she wanted to see from us. We were also brainstorming a bit about different things together. Everything was very clear and she already had the whole design ready in Adobe XD of how she thinks the finished product should look. She sent this to us together with an online prototype (clickable XD prototype). 

During the first week we were mainly busy with setting up the whole project. After we had set up the main project structure I decided to start working on the first commonly used components that we needed right from the start. We decided to go with a Svelte/SvelteKit frontend and with an ExpressJS backend. For the database we decided to go with Supabase, a Firebase alternative that is open source.

Jonah already set up a great GitHub workflow for us, and together we decided what kind of labels we want to be able to assign to our issues. We discussed about how we would work together, we decided to work on every single (small or big) issue in separate branches so we would be able to keep track of our progress very well. This went quite well this week but I noticed that I would sometimes start working on something else that I would stumble upon whilst working on an issue. Because of this I didn't work according to our kind of workflow, and I didn't manage to finish everything I wanted to do for this week. I do not really see this as an issue since this helped me to learn to focus on a single thing, finish it and move on after it is finished. I am very glad that I noticed this already in the first week, I do not think I will have any problems to adapt my way of working. 

After the call with the client on Friday we jumped in a call together to talk about how this week went, the feedback and what we want to do next week. We also discussed everything that went well, could've gone better and what we take with us. This is also when my teammates told me that I should really focus on finishing something first before moving on to the next issue/feature. I am very glad that we are so easy and open to each other because this greatly improves the possibilities to learn a lot during this project. If you would not say anything to one another you would just keep on working the same way you were already doing.

This week we also decided to go with an 'Atomic Design' file structure, where we structure all our components into atoms, molecules, organisms and templates (sorted from small to big). This keeps the structure very clean and makes it easier to find things that you are looking for, if you hold on to this structure it greatly improves your productivity and file structuring. I mainly worked on atoms and molecules this week, these are smaller components or components that contain a few small components. Things like a button, icon or image. 

This is for example the input component:
```svelte
<script>
  import type { InputType } from '$types'

  export let value = ''
  export let type: InputType = 'text'
  export let name = ''
</script>

<style>
  input {
    border: 0;
    font-size: var(--font-s);
    border-radius: var(--border-radius);
    box-shadow: var(--bs-m-down);
    padding: var(--space-m);
  }
</style>

<input on:change on:blur {value} {name} {type} {...$$restProps} />
```
As you can see we import the types for the input (since we work with TypeScript), we store these types in a different directory so we can easily reuse them. We also define the different props that can be given to the input, some with default values. After that we have the styling of the component and right at the end we have the actual input element with some props passed onto it. With the on:change and on:blur we can handle events in the code where we import this component. 
The code above was not very difficult for me to understand since I've already worked with frontend frameworks for a bit. The syntax is a bit different compare to for example React, but I feel like I was adjusting my way of thinking/developing pretty well for working with something completely new for me.

## Week 2
At the end of the first week we already created all the issues for everything that we wanted to have finished for the second week. 