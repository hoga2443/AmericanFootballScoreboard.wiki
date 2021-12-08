Values from the application are written to text files.  The folder which contains the text files is configurable on the Settings tab.  The following file names are used for their respective purposes.

## Away Team Fields
1. AwayTeamName.txt - The name/mascot of the away team
2. AwayTeamScore.txt - The current score of the away team
3. AwayTimeoutsRemaining.txt - The current number of timeouts remaining for the away team

## Home Team Fields
1. HomeTeamName.txt - The name/mascot of the home team
2. HomeTeamScore.txt - The current score of the home team
3. HomeTimeoutsRemaining.txt - The current number of timeouts remaining for the home team

## General Fields
1. Distance.txt - The current distance remaining to obtain a first down, intended for use with down and distance
2. Down.txt - The current down, intended for use with down and distance
3. DownDistance.txt - The current down and distance in a single file
4. GameClock.txt - The time (in minutes : seconds) remaining in the current period
5. Period.txt - The current period
6. PlayClock.txt - The time (in seconds) remaining on the play clock
7. ScoreDescription.txt - A field to show a description of the most recent score (Field Goal or Touchdown)
8. Spot.txt - The yard line on the field where the ball is currently located
9. Supplemental.txt - A general purpose message, intended for use with weather interruptions, etc.

## Timeouts
Timeouts remaining are stored both as a text file and as an image file. In the configurable output folder where the text values are stored, there should be folders AwayTimeouts and HomeTimeouts.  Png files are used because they support transparency.  There should be 4 image files in each folder: 0Timeouts.png, 1Timeouts.png, 2Timeouts.png, and 4Timeouts.png.  The appropriate file is copied to the configurable output folder when it reflects the number of timeouts remaining as AwayTimeouts.png or HomeTimeouts.png.

## Possession
Possession is stored as an image file.  In the configurable output folder where the text values are stored, there should be a folder named Possession.  There should be 2 images in the folder: Possession.png and NonPossesion.png.  The appropriate files are copied to the configurable output folder as AwayPossession.png and HomePossession.png as indicated.