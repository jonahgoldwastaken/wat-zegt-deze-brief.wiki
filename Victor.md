# Victor's Product Biography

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
Just like the previous week we already went into a meeting and created all the issues for this week right after the call with out client on Friday. There was a lot of things that we had to improve/iterate on, a lot of small design changes but also big feature adjustments and additions. On Monday we started the week discussing what had the highest priority and who would pick up what kind of issues. I decided to work on the user and volunteer dashboards, but also on the letter submit flow. These were pretty big features but I managed to get mostly everything done. This was by far the most productive week so far for all of us. We had a very streamlined workflow and divided the tasks very well. Everyone had very clear responsibilities and we all managed to do a lot of work. We also greatly improved our productivity by taking breaks when needed, instead of just working through the whole day without any real breaks like the previous weeks. We had a lot more attention to detail this week, and you can really see that the whole product is taking form really well. It is great seeing our work in the current state since it really starts to feel like a completely functional product.

The volunteer and user dashboards did not take a lot of time to make, we already had a lot of the components needed for these pages and we could just fetch the needed letters from the database with ease. The letter submit flow took a bit more time, this was also because this was the first feature where I had to do a bit more interaction with our API and database. But everything went well and I managed to finish everything that I wanted to complete this week.

We did have a crazy amount of 'smaller' issues, but these smaller issues where not that small after all. A lot of things took so much longer than what we expected, this felt like a setback at first but we managed to look at it in a positive way and decided to just make the best of it. We did not manage to get everything done that we wanted to get done this week, but I do not think that is a bad thing. We just had too high expectations of ourselves. But after all, this was the most productive week we have had so far and we did an absurd amount of work in less time, since we also took some time off from time to time. We decided that it was also important that it stays fun to do for us, and we also wanted to enjoy the nice weather. But still we did so much more compared to last week where we put in much more hours into the project (also working in the evenings from time to time).

```svelte
<Header sticky>
  <Back
    slot="left"
    href={editing ? `/dashboard/letter/${letter.id}` : `/dashboard/letter/${letter.id}/upload`}
  />
  <SpokenText --align="center" slot="middle" text="Organisatie" />
  <Help slot="right" />
</Header>
<main>
  <Form
    noEnhance
    action="/api/letter/{letter.id}{editing
      ? '?editing=true'
      : `?redirect=/dashboard/letter/${letter.id}/deadline`}"
    fields={[
      {
        label: 'Van welke organisatie komt deze brief?',
        placeholder: 'Bijvoorbeeld Belastingdienst',
        name: 'sender',
        type: 'text',
        autofocus: true,
        list: 'sender',
        initialValue: letter.sender,
      },
      {
        name: 'route',
        type: 'hidden',
        initialValue: 'senderRoute',
      },
    ]}
    method="POST"
  >
    <DataList id="sender" options={organisations} />
    <svelte:fragment slot="submit">{editing ? 'Wijzigingen opslaan' : 'Volgende'}</svelte:fragment>
  </Form>
</main>
```

In the code snippet above you see the code of the page for setting the sender/organisation of the letter. Every 'element' with capital letters is a separate component that we import here and pass props to. As you can see is 'main' the only native HTML element that we use directly in this file. It is really great to split everything up like this into components since you are writing reusable code. This way you are not writing the same code over and over again. For example the 'Form' component. It contains a lot of logic and styling that we would not want to write over and over again. Here we just have to import it, pass some props to it and it just works. Combining this with TypeScript is just great, because once you import a component you get the benefit of receiving intellisense on the props that you can use. But you also get type checking on these props, since we use interfaces/types where we define what kind of datatype a props can receive.

## Week 4
This was the last full week we had left to work on the project. We do have some time next week but just enough for some finishing touches and bug fixes. This week we created all the issues in the weekend and on monday. We again divided them on monday and started discussing about the highest priority features/issues. We did not really add any big features this week, but just a lot of smaller ones. A lot of bug fixing and improvements on design and tech. We got very nice feedback on the design and UX from Sanne last week, and did a lot of iterations on his feedback. Tessa also gave us a lot of feedback on the design and flow of the app, this gave us very good structure on what to focus on.

The biggest feature I worked on this week was the toast messages, these are small notification like popups that can appear in the top of the window. They can display an error, info or a success message. I created this very dynamically from an example I found on the Svelte website. You can just call a function called 'addToast' that is located in the 'stores' folder. This function takes a few parameters, like the message, type of toast, duration and if it is dismissible. 

```ts
import { writable } from 'svelte/store'
import type { Toast, ToastProps } from '$types'

export const toasts = writable<Toast[]>([])

export const addToast = ({
  message,
  type = 'info',
  dismissible = true,
  duration = 4000,
}: ToastProps) => {
  const id = Math.floor(Math.random() * 10000)

  toasts.update(val => [{ id, message, type, dismissible, duration }, ...val])

  duration && setTimeout(() => dismissToast(id), duration)
}

export const dismissToast = (id: number | null, all?: boolean) => {
  if (!all) return toasts.update(val => val.filter(toast => toast.id !== id))
  toasts.update(_ => [])
}
```

As you can see in the code above we have two functions. The addToast function adds a toast message to the toasts writable and the dismissToast removes a single or all toasts from the writable. We display these toasts in a component that we have placed on every page where it is needed. The toast automatically gets removed when the duration is over with the setTimeout that I've used in the addToast function.

```svelte
<script>
  import { Toast } from '$molecules'
  import { dismissToast, toasts } from '$stores'
  import Portal from 'svelte-portal/src/Portal.svelte'
</script>

<style>
  section {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    padding: var(--space-m);
    max-height: 100%;
    display: flex;
    justify-content: center;
    flex-direction: column;
    z-index: 1000;
    pointer-events: none;
  }
</style>

{#if $toasts}
  <Portal target="body">
    <section>
      {#each $toasts as toast (toast.id)}
        <Toast {...toast} on:dismiss={() => dismissToast(toast.id)}>{toast.message}</Toast>
      {/each}
    </section>
  </Portal>
{/if}
```

The code above is the 'Toasts' component, we can use this on a page where we want to display toast messages. If there are any toast messages it loops over them and renders the 'Toast' component for each of them. The Toast component is the actual message that gets displayed. This is the Toast component:

```svelte
<script>
  import { createEventDispatcher } from 'svelte'
  import { scale } from 'svelte/transition'
  import { SuccessIcon, ErrorIcon, InfoIcon, CloseIcon } from '$icons'
  import { cubicInOut } from 'svelte/easing'

  const dispatch = createEventDispatcher()

  export let type: 'success' | 'error' | 'info' = 'error'
  export let duration: number
  export let dismissible: boolean
</script>

<style lang="scss">
  article {
    position: relative;
    color: var(--secondary);
    padding: var(--space-s) var(--space-l);
    border-radius: var(--border-radius);
    display: flex;
    align-items: center;
    justify-content: space-between;
    column-gap: var(--space-s);
    margin-bottom: var(--space-xs);
    overflow: hidden;
    box-shadow: var(--bs-l-down);
    pointer-events: all;

    &::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      height: calc(var(--border-radius) / 4);
      background: var(--secondary);
      animation: slider var(--duration) linear forwards;
    }
  }

  @keyframes slider {
    from {
      width: 100%;
    }
    to {
      width: 0%;
    }
  }

  .error {
    background: var(--error);
  }

  .success {
    background: var(--success);
  }

  .info {
    background: var(--info);
  }

  div {
    width: 100%;
  }

  button {
    color: var(--secondary);
    background: transparent;
    border: 0 none;
    padding: 0;
    line-height: 1;
    font-size: 1rem;
  }
</style>

<article
  class={type}
  style="--duration: {duration}ms"
  role="alert"
  transition:scale={{
    opacity: 0,
    duration: 400,
    easing: cubicInOut,
  }}
>
  {#if type === 'success'}
    <SuccessIcon />
  {:else if type === 'error'}
    <ErrorIcon />
  {:else if type === 'info'}
    <InfoIcon />
  {/if}

  <div>
    <slot />
  </div>

  {#if dismissible}
    <button on:click={() => dispatch('dismiss')}>
      <CloseIcon width="0.6em" />
    </button>
  {/if}
</article>
```

This component is mainly just the styling of the toast message, but also has some added logic. If you want to dismiss the toast message we dispatch an eventDispatcher to remove it from the writable. 

I was very happy once again with the progress of this week. We added a lot of nice UI components that really make the application come together. Our productivity was once again really great, we had great teamwork and did a lot of work together. There are not really any negative things I could tell you about the past week, the application feels like it is almost finished and we just have to clean the design up a bit and add extra (nice to have) features.

I feel really comfortable using Svelte at this point, with most issues I feel like I can just come up with the best (or at least a great) solution. I feel very productive and think I understand how to really get the most out of this framework. It was a very fun experience so far and I have learnt so many new things.

## Reflection on myself
Looking back at my knowledge at the start of this project I feel like I have made big steps as a developer but also as a team player. I am very happy with the teammates that I got for this project, we had great communication and gave awesome feedback on each others work and the way of working. This really helped all of us grow. 

Taking a look at my learning goals, it looks like I've accomplished all of them. In the technology section I have definedly accomplished all of them, I feel like I understand how to work with Svelte and SvelteKit very well. I am also very happy with the project structure we have used, everything makes a lot of sense and is very clean. I feel like we could not have done that any better. Looking at the collaboration section I have definedly accomplished all my learning goals, we had great teamwork during the whole project and worked together like a real development team at a company would. We have learnt a lot from each other and helped each other grow as developers but also as team players.

Thinking about all the different courses we have had the past months, I feel like I have utilised them all. We had a great focus on Progressive Enhancement (Browser Technologies), created an application for low literate users (and tested the application with them) and had to adjust everything accordingly (Human Centered Design). We work with real-time data for the chat and validations (Real-Time Web). We have a great setup for our styling so everything is styled according to the design, and everything is the same everywhere in the application (CSS to the Rescue). And created a fully working full-stack web application that functions really well and is scalable (Web App From Scratch / Progressive Web Apps). 

I feel like I have really learnt a lot during this whole minor, and it feels great how everything came together during this final project. The application is almost 'production ready', and that is what we where going for. Looking back at my knowledge when I started doing this minor, and comparing it to how far I've come in just a few months is great. I have learnt so many new things and became so much more productive and knowledgeable.