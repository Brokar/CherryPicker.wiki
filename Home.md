**J** _N_
# Literature

# The cherrypicker
On a random map, pick up the most berries in x amount of turn. Turn based game.

## Code standard
Our code style should respect [PEP8](https://realpython.com/python-pep8) guidelines, being the most important point for us: 
* [naming-styles](https://realpython.com/python-pep8/#naming-styles)
* [meaningful-names](https://realpython.com/python-pep8/#how-to-choose-names)
* [maximum-line-length-and-line-breaking](https://realpython.com/python-pep8/#maximum-line-length-and-line-breaking) (Although another value could be consider)
* [tabs-vs-spaces](https://realpython.com/python-pep8/#tabs-vs-spaces)

## Git working rules

1. We keep the master/main branch for release code and work on prototyping, new features or bug fixes on other branches.
The naming of these branches should be <developer-nick>/<type-of-branch>-<meaningful-name> where <type-of-branch> is:
* pt for prototyping
* nf for new feature
* bf for bug fix
E.g. `git checkout -b jlm/nf-player-control`

2. No fast forward is allow when merging (use --no-ff).
E.g. `git merge --no-ff jlm/nf-player-control`

3. After merging a branch, this one can be deleted.

4. Never use --force option for any Git command (except for rebase in your branch)

## Milestones
### 1. Create Python game
Object oriented. 
-Choose code standard. 
-Git structure. Framework? Numpy?
#### Generate random map
#### Create player (controllable) 
#### Create bot(s) (simple random actions)
#### Define a start and end for the game.
### 2a. Create AI
#### Action
#### Perception
#### Fitness function
### 2b. Create graphism
-Pygame ?
### 3. Improve game
#### -Day/night
#### -Real time
#### -Skill trade off (movement speed, pick up speed, vision, carrying capacity)
#### -Map obstacle
#### -More bot
#### -Diplomacy
#### Campaign