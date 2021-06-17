# Jonah's Product Biography

## Learning goals

- How to structure & manage a project with other people involved, bringing them on in the process and mould to _our_ needs.
- Learn how to voice my opinions while leaving room for others to provide their own.
- Guide people who are at a lower skill level through more advanced topics to help them improve their skills.

## Week 1

In week 1 I have been busy setting up the project structure. We all wanted to to use SvelteKit, as it is a new technology that looked simple and easy to use for prototyping with a mindset that aligns with having a progressive-enhanced-first approach. I also set up a Kanban board in GitHub, and set up some labels with Victor to easily see what every issue is a part off.

Other technologies we use, at least for now, is an ExpressJS backend and Supabase. The last of which is an up-and-coming (yet-to-be) open-source(d) Firebase alternative. The nice things about Supabase is that it has database, file storage and authentication included, all very secure with the ability to shield of parts of your data with policies.

Before that though, we had a good kickoff with Tessa, the client for the project. After which we immediately started with writing out the debriefing, project planning and general task delegation.

I also created a little tool that helped with keeping up with sprints in GitHub, which can be found [here](https://github.com/theonejonahgold/milestone-sprint). This little tool puts all tasks in our backlog that are in the current milestone to the "To do" column, which automates a lot of manual dragging and dropping of cards.

Talking about the project itself, I focused on global general styling for colours, text, margins and other general CSS. The registration flow I also touched upon, making sure you can register an account with extra information attached to your account. I did this by learning a little bit of PostgreSQL to add extra data to a new table when a new account was created. These two parts of the Supabase back-end are separated, so when you want to add data to a user account you have to do that like this:

```sql
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.users (id)
  values (new.id);

  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

This little piece of code creates a new rows inside the `public.users` table every time a new row is inserted in the `auth.users` table. In the public table we store the role of the user ("user" or "volunteer") and the name if they supply one. In our back-end, the code looks a little something like this, using the supabase client in our express back-end:

```javascript
router.post("/register", (req, res) => {
	const { email, password, role, name } = req.body;
	/**
	 * Don't register if no role is supplied. A role _has_ to
	 * be supplied.
	 */
	if (!role) return res.status(400).send("Please provide a user role");

	/**
	 * Register using the given email and password with the
	 * supabase auth client.
	 */
	const { user, error, session } = await supabase.auth.signUp({
		email,
		password,
	});
	if (error)
		return res.status(500).send("error while registering user:", error);

	/**
	 * With the new user object from the register function,
	 * we can now update the user role in our "public.users"
	 * database to include all information necessary for the
	 * app to function properly.
	 */
	const { error: updateError } = await supabase
		.from("users")
		.update({ user_role: role, name })
		.eq("id", user.id)
		.single();
	if (updateError)
		return res.status(500).send("error updating user row:", updateError);

	res.status(303).redirect("/register/success");
});
```

All with all, I'm very satisfied with the decision to use Supabase right now. Registering is super easy, and we immediately get an authentication token to use inside the application. I'm very excited to continue working on this project, and start working on some very interesting and tough features. 😊

## Week 2

The second week started off strong. With the retrospective on friday, we realised we had to define a clear scope of thing we wanted to finish during the week. When we started on Monday, everything was already laid out for us, which made it very easy to just get going. I was in for a rough week though.

The biggest road block of the week, and maybe even the entire project, was that SvelteKit doesn't have file uploads through form submissions implemented yet. This means that we can't implement uploading pages with progressive enhancement in mind, which we do want.

I have looked over the entire internet to find a solution, and thanks to [vonadz](https://github.com/sveltejs/kit/issues/70#issuecomment-830799681) for their solution to adding file upload support and [joshnuss](https://github.com/supabase/supabase/discussions/1002#discussioncomment-560098) for adding a way to upload files to Supabase by using fetch instead of the Supabase client (as storage support inside a NodeJS environment wasn't supported yet). With this implemented, we can upload pages using a form.

By implementing these fixes, I could finally create my page upload route:

```typescript
// in src/routes/api/letter/page.ts

// RequestHandler comes from SvelteKit. The object inside is the contents of the request body.
export const post: RequestHandler<
	Locals,
	{
		'letter-id': string
		files: {
			page: {
				filename: string
				mimetype: string
				encoding: string
				file: Buffer
			}
		}
	}
> = async ({ body }) => {
	const filePath = `${uuid()}.${body.files.page.mimetype.split('/')[1]}`

	// Thanks from joshnuss and his commet at https://github.com/supabase/supabase/discussions/1002#discussioncomment-560098 for this piece of code
	const path = `${client.storage.url}/object/pages/${body['letter-id']}/${filePath}`
	const headers = client.storage.headers

	const formData = new FormData()

	formData.append('', body.files.page.file, filePath)
	formData.append('cacheControl', 3600)

	const res = await fetch(path, {
		method: 'POST',
		headers,
		body: formData,
	})

	if (!res.ok)
		return {
			status: res.status,
			body: await res.json(),
		}

	return {
		status: 303,
		headers: {
			location: `/dashboard/letter/${body['letter-id']}`,
		},
	}
```

With this implemented, I could finally continue with the image upload feature, and had it done very quickly afterwards.

Alongside this, I was working on registration and login. This was really easily implemented with Supabase. The only thing I had to fix is that the supabase session is consistent between the functions and on the front-end, so with the same "handle" function as for the file upload, I created a little piece of code that puts the supabase auth session in a cookie for safekeeping:

```typescript
export const handle = () => {
	const cookies = cookie.parse(request.headers.cookie || "");
	request.locals.cookies = cookies;
	const response = await resolve(request);
	const session = client.auth.session();

	// If there is a session, but no cookie, set the cookie with the authentication token.
	if (!cookies["sb:token"] && session)
		response.headers["Set-Cookie"] = cookie.serialize(
			"sb:token",
			session.access_token,
			{
				maxAge: 60 * 60 * 8,
				path: "/",
				sameSite: "lax",
			}
		);
	// If there is no session, but there is a cookie, remove the cookie.
	else if (cookies["sb:token"] && !session)
		response.headers["Set-Cookie"] = cookie.serialize("sb:token", "", {
			maxAge: 0,
			path: "/",
			sameSite: "lax",
		});
	// If the cookie is not the same as the access token in the session, update the cookie to match the session token.
	else if (cookies["sb:token"] !== session?.access_token) {
		response.headers["Set-Cookie"] = cookie.serialize(
			"sb:token",
			session.access_token,
			{
				maxAge: 60 * 60 * 8,
				path: "/",
				sameSite: "lax",
			}
		);
	}
	return response;
};
```

Although I did a lot this week, I feel like it wasn't as satisfactory as the first week. The issues I had to deal with were very frustrating, and because of that my enjoyment was quite low. I'm glad it's all over with though, so we can move on to the next week.

To make things smoother for us in the next week, I created a little action that creates branches for issues that we want to work on during the current sprint. The branch has the number of the issue inside it for issue cross-referencing, and when you push to that branch the issue gets converted into a pull request for that branch. Everything is seemlessly connected this way, and it makes managing issues and pull requests a lot easier for us. We had to constantly link issues to pull requests to make sure everything was synched up. Not anymore! The code for this action is in a seperate repository called [issue-branch](https://github.com/theonejonahgold/issue-branch). Check it out!

## Week 3

After the sluggish week that was week 2, I was ready to go steaming again this week. Just like last week, we planned out what we were going to do, mentioned our strong and weak points and what we were going to take with us from that. We were going very strong as a team together, and I'm very glad we were constantly learning from each other.

This week I really learned a lot more about Atomic Design, and how to implement it properly in a code structure. [This article by Ben Fox][atomic-design] explains in a lot of detail what the differences are between each component level in Atomic Design (at least to him). This clicked very well with me, and I wanted to apply this differentiation from this week onward.

The most notable contribution to that factor is the CarouselPage, a template that can be used everywhere a letter carousel is necessary in the page. It has the same general layout structure: a header, the carousel and an optional footer. It takes pages, passes them on into the carousel, and fills up the header and footer with the content you supply. This makes creating a page with the carousel as the main feature extremely easy. I am really proud of it! Here is an example of how you would use the template inside a page, using a more barebones version of the "page upload" page:

```svelte
<!-- The selectedPages and pages props are variables that can be changed by the standard components inside the template, so it's best to "bind" them, so these changes get sent back upward as well. -->
<!-- The title and backLink are both sent to the header, as the template always includes a header -->
<CarouselPage
	bind:selectedPage
	bind:pages
	title="Upload pagina's"
	backLink="/dashboard/letter?step=4&id={letter.id}"
>
<!-- The main content of the CarouselPage. Notice the "empty" slot. This means that this component is only shown when there are no pages to show. When there are pages, this FileInput/Loader component (from "this") gets changed out for the carousel -->
	<svelte:component
		this={loading ? Loader : FileInput}
		slot="empty"
		name="page"
		large
		on:change={changeHandler}
	>
		Upload de eerste pagina
	</svelte:component>
	<!-- This footer is only shown when there are pages to show, so there is no footer at all when you first start uploading pages for a new letter. -->
	<svelte:fragment slot="footer-full">
		<div>
			<PageList
				on:remove={removeHandler}
				on:move={moveHandler}
				bind:selected={selectedPage}
				bind:pages
			/>
			<svelte:component
				this={loading ? Loader : FileInput}
				slot="empty"
				name="page"
				--size="var(--space-xxxl)"
				on:change={changeHandler}
			>
				Pagina
			</svelte:component>
		</div>
		<Button
			href="/dashboard/letter/${letter.id}/organisation"
		>
			Pagina's opslaan
		</Button>
	</svelte:fragment>
</CarouselPage>

```

A couple notes: `<svelte:component>` and `<svelte:fragment>` are both elements provided by Svelte with special features. The first one allows you to change what component is rendered based on the value of the "this" prop. In this example, when the "loading" variable is set to `true`, the `<Loader />` component is rendered, otherwise the `<FileInput />` is rendered. All the props you add to `<svelte:component>` get passed onto the component being rendered. `<svelte:fragment>` is an element that doesn't render any HTML element on the page. This means that it's nice for creating containers for your HTML and components, without adding another div into the mix if it's unnecessary.

We've used this template in a lot of places, which is exactly what a template is for. I'm really proud I managed to get this together, and it feels like I'm becoming better at applying Atomic Design principles.

Apart from this I only really worked on small issues, which was nice for a change. I was a little burned out from last week with the difficult problems, so taking a step back was the right decision.

This gave me time to test the app with a person inside our target audience, Wei, who's test results you can find on the [Test with Wei]('./test-with-wei) page. It was really informative to test with someone who actually profited from using the app, and I'm really thankful to have had the opportunity to gain insight from it.

## Week 4

This week, again, we prepared properly and distributed tasks evenly among the team. This time we did it on a monday though, as Victor had to leave early on Friday. No sweat, within an hour we were up and running again. Props to us!

This week it was all about improving features that were already implemented, while Ben was still working on the chat feature. During the feedback session the week prior, we got a lot of feedback on the UI stack and general User Experience improvements, so I took it on myself to implement a lot of this stuff.

The nicest of which is the "change page order" feature. Now, you can change the order of the pages in your letter by dragging and dropping them around. I did this using the Drag and Drop API available in web browsers. It was very intuitive to set up with just three event handlers: dragstart, dragover and drop.

```typescript
// Attach the right data to the drag event. Tell the dataTransfer that it is a "move" instead of a "copy" dataTransfer.
function dragStartHandler(e: DragAndDropEvent) {
	e.dataTransfer.setData("text/plain", e.currentTarget.src);
	e.dataTransfer.dropEffect = "move";
}
// Make sure that the element that the page is being dragged upon knows that this is about a "move" dataTransfer, as it otherwise will not cooperate with the drop event.
function dragOverHandler(e: DragAndDropEvent) {
	e.preventDefault();
	e.dataTransfer.dropEffect = "move";
}
// Get the image from the dataTransfer, find the old and new indices of the image (basically where it needs to move from and to in the array of pages) and set it upwards so that the place where the pages are coming can handle the state change.
function dropHandler(e: DragAndDropEvent) {
	e.preventDefault();
	const data = e.dataTransfer.getData("text/plain");
	const oldIndex = pages.findIndex((page) => page === data);
	const newIndex = pages.findIndex((page) => page === e.currentTarget.src);
	dispatch("move", {
		oldIndex,
		newIndex,
	});
}
```

And now you just have to add the `draggable="true"` attribute to the images, and we can drag and drop them around.

This week was a lot of fun. I got to work on all kinds of small and fun little features like these, that are just a delight to create and use. I am definitely noticing that although my technical skills may be high, I enjoy the more UX-oriented parts of programming way more. I'd much rather be working on features like this constantly instead of fixing complex back-end issues.

Apart from this issue I mostly concerned myself on the UI stack; zero- and loading states. I created a loading spinner that I implemented in some places and improved the zero state on the home page so that it was more obvious to users what was expected of them (per feedback from the test with Wei). All in all a very enjoyable week work wise, got a lot of small but noticable things done.

## Reflection

With the final week mostly used for improving and fixing the things we already created, making sure that what we have created is robust. It's time to reflect on what I've accomplished during this project, and if I've learned what I set out to learn.

I want to start with the learning goals, the first one of which is about project management and structuring a project to fit multiple people's needs. This is something I have definitely learned during this time, and I have enjoyed working on during the first couple of weeks. We have consistently used the tools I created with a very possitive impact on our general productivity and thus output. I do know that I don't want to be a product owner though. I think that's too much for me to handle. I want to be working on the project, make sure that our workflow is smooth as butter. I don't really care for upholding relationships with the client, I'd rather show them what we've created and make them proud that way and leave it at that.

I have definitely become more humble about how I share my opinion, in general even. I am very outspoken, but do listen to what the other person has to say when discussing a topic. This interweaves nicely into the last learning goal, giving guidance to people at a lower skill level, as I notice that when teaching something to someone I really drive my opinion through my explanations, instead of keeping it more objective. It helps to be subjective when teaching certain things, like how to approach something "in the right way", but I don't have to constantly interject and voice my opinion about the way the other person writes their code. That's just completely unnecessary and honestly shouldn't bother me. It's an interesting learning moment though, and I'll keep looking out for moments where I notice this happening.

Talking about skill level, I mostly just applied what I already knew. I learned a lot of new browser APIs, but didn't really see myself grow in the way I write my code. I did improve in general structure and code organisation, and I think I'll mostly take that with me.

I think I applied a little bit of everything I learned this minor to this project though. I learned a lot from these subjects individually, and have applied this newfound knowledge onto the project. We've applied a Progressive Enhancement-first approach, learned from Browser Technologies, really learned how to look through the eyes of our target audience by testing our product with them in a very loose and off-handed way, learned from Human Centered Design, created a chat feature that works in real time, learned from Real-Time Web, had a great general setup for styling with CSS Custom Properties we could reuse throughout the project, learned from CSS to the Resuce, and put all of this in a neat package that is robust and scalable, learned from Web App From Scratch and Progressive Web Apps. The only thing I'd say we didn't focus as much on is the actual PWA part of the Progressive Web Apps subject: the web app is not installable and has no web manifest. It also misses push notifications, which is a defacto PWA feature. If we had implemented all of these features we would've completed the minor at 100% with zero deaths, but at least we came 95% of the way.

I want to thank the coordinators of the minor for creating this amazing curriculum, Tessa for providing us with a great project to work on and all the teachers who taught us all the subjects with great passion and enthusiasm. This was an experience like no other, and I'm glad I got to go through it and come out wiser than I could've ever imagined.
