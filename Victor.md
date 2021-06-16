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
At the end of the first week we already created all the issues for everything that we wanted to have finished for the second week. We started the week discussing what features have the highest priority and deciding how we would divide the tasks. We did a lot of work together in calls, but would also work on our own quite often to be able to focus a little bit better. We noticed that mainly Jonah and myself would distract each other a lot since we just really like to talk, and working on our own worked really well when we just really wanted to get stuff done. 

This week I had a lot of smaller features/tasks to work on, and one bigger feature that took a bit more time. I created the language picker component for the user. This way the person that needs help with a letter could possibly get an explanation in their own native language. Since we are working from a Progressive Enhancement mentality we wanted to create everything progressively enhanced. This is made creating these kinds of components a bit harder for me since I was not really thinking about Progressive Enhancement a lot before this. I also wrote an [article](https://victorboucher.dev/blog/progressive-enhancement) about this for the minor. 

```svelte
<div>
  <form on:submit|preventDefault>
    <label>
      Zoek hier naar talen
      <input
        name="query"
        placeholder="Bijvoorbeeld Nederlands"
        bind:value={filterValue}
        type="search"
      />
    </label>
    {#if !js}
      <Button>Zoeken</Button>
    {/if}
  </form>

  {#if chosenLanguages.size}
    <section>
      <SpokenText text="Geselecteerd" />
        {#each languages.filter(lang => chosenLanguages.has(lang.code)) as lang (lang.code)}
          <form
            method="POST"
            on:submit|preventDefault={submitHandler}
            action="/api/languages?query={$page.query.get('query')}"
	  >
            <input type="hidden" name="code" value={lang.code} />
            <button>
              {#if loading === lang.code}
                <Loader --size="var(--space-xs)" />
              {:else}
                <input checked type="checkbox" />
              {/if}
              {lang.name}
            </button>
          </form>
        {/each}
    </section>
  {/if}

  <section>
    {#if chosenLanguages.size}
      <SpokenText text="Overige talen" />
    {/if}
    {#each languages
      .filter(lang => !chosenLanguages.has(lang.code))
      .filter(lang => !filterValue || lang.name
      .toLowerCase()
      .includes(filterValue.toLowerCase())) as lang (lang.code)}
      <form
        method="POST"
        on:submit|preventDefault={submitHandler}
        action="/api/languages?query={$page.query.get('query')}"
      >
        <input type="hidden" name="code" value={lang.code} />
        <button disabled={chosenLanguages.size >= 3}>
          {#if loading === lang.code}
            <Loader --size="var(--space-xs)" />
          {:else}
            <input disabled={chosenLanguages.size >= 3} type="checkbox" />
          {/if}
	  {lang.name}
        </button>
      </form>
    {/each}
  </section>
</div>
```

You can ignore a lot of stuff that happens in the code above, but for example the button that is enclose in an if statement only gets rendered when no client-side JavaScript is available. We do this because the app filters depending on the query in the input in real-time, but when you have no client-side JavaScript this is not possible, so you would have to post the form and refresh the page with the button that gets rendered. We do about the same when someone clicks on a language. Since we can store it in real-time if client-side JavaScript is available, but when it is not we just do a regular post request.

I am very satisfied with how this week went, it was a huge improvement compared to the first week. We completed everything that we wanted to do for this week. We were very productive, the workflow was great and we had great communication. I also greatly improved on focussing on a single issue and finishing it before working on something else. We were giving a lot of feedback to each others code and way of working during the week, this is something that we are building and improving us. This makes us a great team and is making is improve very well.
We did notice that we could really focus a bit more on our 'attention to detail'. Mainly talking about the design, we missed a lot of small design things that we did not do according to the design of Tessa. We also noticed that we did not take many breaks and got stuck on things quite often, once we got stuck we just kept going instead of asking one of the others for help of their opinion. But it can really help to take a break from time to time so you can look at your code with a fresh mind. This is something that we will definitely take with us the coming weeks.

Looking at my own work I think I am adapting to working the 'Svelte way' very well, it is very different from what I am used to be doing but I am really liking it so far. Working with Svelte has really opened my eyes of what is possible productivity wise, and since Jonah already has a lot more experience with it I am learning a lot from him. He often knows what the best solution to a problem is, and can explain his opinions very well. 

## Week 3

## Week 4

## Week 5

## Reflection on myself
