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
