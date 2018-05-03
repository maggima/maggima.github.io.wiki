## Setting up Github Pages locally

You can set up a local version of your Jekyll GitHub Pages site to test changes to your site locally.



## Git

1. Install [Git](https://git-scm.com/downloads) on your machine

2. Open Git Bash and configure Git tooling (to be done only once)

   ```bash
   $ git config --global user.name "[name]"
   ```

   ```bash
   $ git config --global user.email "[email address]"
   ```



## Ruby

We recommend using [Bundler](http://bundler.io/) to install and run Jekyll. Bundler manages Ruby gem dependencies, reduces Jekyll build errors, and prevents environment-related bugs. To install Bundler, you must install [Ruby](https://www.ruby-lang.org/).

1. Install Ruby on your machine

   1. For Windows : [Ruby Installer 2.5.1-1](https://rubyinstaller.org/downloads/)

   2. Debian / Ubuntu

      ```bash
      $ sudo apt-get install ruby-full
      ```

   3. MacOS (Homebrew)

      ```bash
      $ brew install ruby
      ```

2. Open Git Bash and check that ruby is correctly installed

   ```bash
   $ ruby --version
   ```

3. Install Bundler

   ```bash
   $ gem install bundler
   ```

   ​

## Github

1. Create an account on [Github](https://github.com/join?source=header-home) and/or Sign in.
2. Go to the [main repository](https://github.com/maggima/maggima.github.io/tree/example#fork-destination-box) and Fork a copy to your personal account.

<img src="images/fork.png" height="100px" />

4. Copy the address of your forked repository (Following button on Github)

![Clone](images/clone.png)

5. Open Git Bash and clone the repository to the desired location

   ```bash
   $ cd [Desired folder path]	# Example : cd C:/MyProjects/Jekyll/
   $ git clone [url]
   ```

6. Enter the directory of the repository

   ```bash
   $ cd [directory name]
   ```

7. Install the gems contained in the Gemfile (to be done only once)

   ```bash
   $ bundle install
   ```




You now have an operational Jekyll website. Test it by executing the following command :

```bash
$ bundle exec jekyll serve
```

Your website should now be available at : http://localhost:4000



## Structure of the Jekyll website

### Top navigation bar

The menu is described in _data/navigation.yml. Here is an example of it's structure :

```yaml
- title: "Home"
  href: "/"
- title: "Folder 1"
  href: "/pages/folder1/"
- title: "Folder 2"
  href: "/pages/folder2/"
  subitems:
    - title: "Sub Folder 1"
      href: "subfolder1/"
    - title: "Sub Folder 2"
      href: "subfolder2/"
```

![Top navigation](images/topnavbar.png)

### Content pages

All the pages (except the home page) are stored under the **pages** folder. We chose to group them in folders by topics for ease of use.

All the pages are written in Markdown and can contain html. They also contain a special header that can describe the page, the order in navigation, etc...

#### Example

```yaml
---
layout: left-menu
title: TramoSeats
description: This page describes the TramoSeats algorithm
category: Seasonal Adjustment
order: 1
---
```

#### Description of the tags

- **layout** : 
  - *left-menu* : if the side navigation menu must be shown
  - *default* : if the page must be displayed on the full width (no left navigation menu)
- **title** : Title of the page that will be shown in the browser's tab and in the left menu if shown
- **description** : Optional description of the current page content
- **category** : Category name that will be displayed in the left navigation bar. Pages will be grouped by category names in the same menu entry.
- **order** : order of the current page in its navigation group



### Side navigation menu

![1524655602674](images/leftnavbar.png)



## Useful resources

### Git / Github

- [Git Handbook](https://guides.github.com/introduction/git-handbook/)


- [Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)
- [GitLab](https://lab.github.com/) + [Video](https://www.youtube.com/watch?v=9S0p8YMQzsM)

### Jekyll 

- [Jekyll documentation](https://jekyllrb.com/docs/home/)


- [Setting up a Github pages site locally](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/)

### Markdown

- [Markdown Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

  ​