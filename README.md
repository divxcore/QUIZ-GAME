# QUIZ-GAME
#A quiz game by using python language.
#creating a quiz game
print("welcome to the QUIZ game")
ans = input("do you want to play?\n").lower()
score = 0
if ans == "yes":
    print("YAY! HERE WE GO")
else:
    quit()

    #1
ans = input("what is the full form of CPU?\n").lower()
if ans == "central processing unit":
    print("correct!")
    score += 1
else :
    print("incorrect!")
    #2
ans = input("what is the full form of GPU?\n").lower()
if ans == "graphical processing unit":
    print("correct!")
    score += 1
else :
    print("incorrect!")
    #3
ans = input("what is the full form of RAM?\n").lower()
if ans == "random access memory":
    print("correct!")
    score += 1
else :
    print("incorrect!")
    #4
ans = input("what is the full form of ROM?\n").lower()
if ans == "read only memory":
    print("correct!")
    score += 1
else :
   print("incorrect!")
   #5
ans = input("what is the full form of psu?\n").lower()
if ans == "power supply":
    print("correct!")
    score += 1
else :
    print("incorrect!")
print("Congratulations! you completed the game")
print("you got " + str(score) + " questions correct!")
print("you got" + str((score/5)*100) + "% correct!")
