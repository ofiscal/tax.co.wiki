# Set up some software

Download this Git repository, with `git clone https://github.com/JeffreyBenjaminBrown/tax.co`.

In the example below, I have located that folder at `/home/jeff/javeriana/tax.co`. You'll want to put it somewhere else; change those paths accordingly.

Install Docker. (This is actually optional, but the way to use tax.co without Docker varies across operating systems and would be hard to document, so we have not.)

Get the latest Docker image of tax.co, by running `docker pull jeffreybbrown/tax.co:latest`. (Or you could build it yourself from [the Dockerfile](docker/Dockerfile).)

Each time you run it, Docker will create a virtual Linux (specifically Ubuntu) system. By default that system is disconnected from your native system; actions in the Docker container cannot affect the rest of your system. However, you can "mount" a native folder to a folder in the Docker system, which causes them to share their contents; you can read and write to the file from either system. (Once Dockmer has control of a folder, you might need to use `sudo` to modify it from outside of Docker.)

Run the Docker image, mounting your native tax.co folder to the `/mnt` folder in the Docker image: `sudo docker run --name tax-co -p 8888:8888 -itd -v /home/jeff/javeriana/tax.co:/mnt jeffreybbrown/tax.co`. This starts a Docker container named `tax-co`. (A Docker "container" is an environment running the code in a Docker "image".)

Open a Bash view into that Docker container: `sudo docker exec -it tax-co bash`.


# Get the data

The project uses the [data found here](https://livejaverianaedu-my.sharepoint.com/:f:/g/personal/brown-j_javeriana_edu_co/Ev-W6b6TILRCk8oApROTz1YBvUQNX_HcsaAacj2xpwAIXQ?e=bbyI9j). Copy the two `.tgz` files in the `surveys/` folder, and the file `coicop-vat.csv` from the `vat/` folder, into `tax.co/data/` on your computer. (To my knowledge, this has to be done manually; the OneDrive repository for Universidad Javeriana disallows the use of tools like wget and curl.)


# Run the code

First, from `tax.co/data/`, run `make raw_data`. This will extract the contents of the two archives you downloaded, rename them as needed, and move them into some appropriately-structured folders.

Then, from the project's root folder (`tax.co/`), run `make vat_pdf_1`. This will build a lot of data sets, and some images, and some tables, and finally a pretty PDF report.

If your computer's resources are lke mine, you might have to kill your web browser when building the subsamples. (make echoes each command it's about to run to the screen, so you what it's doing; when it says `PYTHONPATH='.' python3 python/subsample.py`, it's building the subsamples.)


# Hack the code
## Two ways to run Python in the Docker container

You can run a Python REPL in the Docker container. This gives you the advantage of a searchable command history. However, graphics cannot be viewed from within it; they must be output to a file, which can then be viewed from a (native) application.

Alternatively, you can run iPython. This lets you run and edit code in a .ipynb document, which can include graphics, from a browser (e.g. Firefox, Chrome).

I typically open two Bash views into the same Docker container, and run iPython in one and a Python REPL in the other. When I want to explore graphics I use the browser; the rest of the time I use the REPL.


## Running Python in Bash in Docker

From within the Bash view, change directories to the one where the code is mounted: `cd /mnt`.

Run `python3`. Now you're in a Python shell, which is running within the Bash shell, which is running within the Docker container.

Finally, you can execute the code: `exec(open("vat.py").read())`.


## launching iPython from Bash in Docker

Run this: `opt/conda/bin/conda install jupyter -y --quiet && /opt/conda/bin/jupyter notebook --notebook-dir=/mnt --ip='*' --port=8888 --no-browser --allow-root`.

It will process for a little while, and then display a URL you can visit to interact with iPython.


# To quit Docker

Exit Python with `exit()`. Now you're back in the Bash shell; you can futz around there and return to Python with `python3`.

Exit the Bash shell with `exit`. (If it's busy running the iPython server, first close that with Ctrl-C.) Now you're back in your native OS shell. The Docker container named `anac` is still running; you can open up a new Bash view into it with `sudo docker exec -it anac bash`.

Quit `anac` with `sudo docker stop anac`. Now it's stopped, but it's still on your system; you can restart it whenever you want with `sudo docker start -ai anac`.

When the container is stopped, you can remove it with `sudo docker rm anac`. You don't really ever need to do that.
