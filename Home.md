To add a new server link, follow the following steps:

In your configuration file, add a new node.

Example:
```yml
example:
```

Under that node, we have a few options:

`name`: This is the name that will appear in the server links menu. We can use color codes in this name.

`link`: This is the link that the server link button will redirect to.

`weight`: This is not required to be put in, but it allows you to sort your server links menu. Links with a higher weight will appear closer to the top in the server links menu. If the weight option is not defined, the link will be assume to have a weight of 0.

```yml
example:
  weight: 10
  name: "&4You&fTube"
  link: "https://youtube.com"
```