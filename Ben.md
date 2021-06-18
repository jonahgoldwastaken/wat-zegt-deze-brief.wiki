Learning goals

- Learning and using Svelte to build applications
- Learning and using Typescript to build applications
- How to progressively enhance an application with a framework
- Learn about Supabase
- Collaborating in a development team
- Create applications that provide a pleasurable experience for the user
- Test effectively with the users (testing, setting up the test,)
- Having clear and effective communication with a client 

## Week 1

In week 1 we started off the the week with a kickoff with Tessa. Tessa is an alumni from Communication and & Multimediadesign and the concept for Wat Zegt Deze Brief was her graduation project. During the kickoff she explained what the concept, we discussed what we were expecting from each other and she provided us with the designs for the application. The concept of Wat Zegt Deze Brief was especially interesting to me because my mothers fits in the target group of the application and I've experienced how frustrating it can be for her when she receives letters but hardly understands what is written in it because she is low-literate in Dutch. Me and my sister will most of the time explain letters for her and I think the concept of Wat Zegt Deze Brief really could help these people.

After the kickoff I wrote the problem statement, design challenge, client description, description of the assignment and stakeholders definition for the debriefing. 

For this concept we are going to make a Web Application with Svelte-kit, Typescript and Supabase. I've never worked with this tech before so in the first week I felt it was important for myself to learn the basics of these tools. I started out with following the tutorials that are in the documentation of Svelte and Typescript. These gave me a basic idea of the core concepts in Svelte and Typescript. Since we are going to making components with the Atomic Design methodology, we started of the week by making reusable components. This was a perfect chance for me to apply the knowledge I've learned in the Svelte tutorial and get some hands-on experience. These are some of the components I made during the first week. A NavItem component and a Icon component

```svelte

// Icon component

<script>
	import Icon from './Icon.svelte'

	export let route: string = '#'
</script>

<a href={route}>
	<Icon>
		<slot />
	</Icon>
</a>

// NavItem component

<script>
	export let color: string = ''
</script>

<style lang="scss">
	div {
		display: block;
		width: 100%;
		height: 100%;
		position: relative;

		:global(svg) {
			display: block;
			position: absolute;
			top: 0;
			left: 0;
			width: 100%;
			height: 100%;
			fill: var(--color);
		}
	}
</style>

<div style="--color: {color}">
	<slot />
</div>

```

During the first week I started to get the basic concepts of Svelte, but I still felt I needed to learn a lot more so I could contribute more to the team. What really helped me understand the basics of Svelte was dabbling with it in my free time. I would follow the tutorials of 
The Net Ninja and the Svelte Official tutorial and try to understand each concept/technique of Svelte before I moved on to the next thing. During the workdays this came in really handy, because I was applying the knowledge I learned in my free time and was also getting more experience in Svelte.

These are some basic things I made in my free time following official Svelte Tutorial and the Net Ninja tutorial:

```svelte
<script>
    let name;
    let beltColor;
    let age;
    let skills = [];

    function handleSubmit() {
        console.log(name, beltColor, age, skills)
    }
</script>

<form on:submit|preventDefault={handleSubmit}>
    <input type="text" placeholder="name" bind:value={name}>
    <input type="text" placeholder="belt color" bind:value={beltColor}>
    <input type="number" placeholder="age" bind:value={age}>
    <label>Skills:</label>
    <input type="checkbox" bind:group={skills} value="fighting">fighting<br>
    <input type="checkbox" bind:group={skills} value="sneaking">sneaking<br>
    <input type="checkbox" bind:group={skills} value="running">running<br>
    <button>Add person</button>
</form>


```



