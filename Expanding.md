# Adding a New Command to Your Bot
To expand the functionality of the Discord bot, you can easily add new commands. Follow these steps to create and add a new command to your bot:  

### Create a New Command File:  
Start by creating a new Python file inside your "commands" directory. For example, you can name the file mycommand.py.  

### Define the Command:  
In the newly created file, define your command using the discord.py library. Here's an example of a simple command that says hello to the user:
```python
import discord
from discord.ext import commands
class MyCommand(commands.Cog):
    def __init__(self, bot) -> None:
        self.bot = bot

    @commands.command(
        name="hello",
        help="Says hello to the user",
        usage="hello",
    )
    async def hello(self, ctx) -> None:
        await ctx.send(f"Hello, {ctx.author.mention}!")
```  

### Add the Command to the Bot:  
To make your new command available to the bot, create an async def setup function at the end of your command file. Inside this function, add the command using bot.add_cog. Replace "MyCommand" with the name of your command class:  

```python
async def setup(bot: commands.Bot) -> None:
    bot.add_cog(MyCommand(bot))
```