# AI Assisted Indexing

A pattern that works is like this:

- Use Github API to pull down a list of your repos 
- Provide that data (CSV/JSON) to an orgsanisation agent 

Your prompt can be something like this:

"You are an organisation assistant. See: repos.json. This contains a list of all my Github repositories. You must identify {{number}} categories. Each category represents a major recurrent collection of repositories. For example: home automation projects. Once you have identified the 10 categories, create a json array for each (for example: home-automation.json). In this array, provide the repositories' name, creation date, path."