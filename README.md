# Quize-game
#creating a list of questions each question is stored in 
questions = [
  {"question":"What is Python?", "answer":"interpreted programming language"}
  {"question":"Is list mutable or immutable?","answer":"mutable"}
  {"question":"Whic dataype has key-value pair?","answer":"dictonary"}
#initialize score to 0
score=0
#loop through each question in the list
for q in questions:
#Ask the user question"
    user_answer = input(q["question"])
  #compare user's answer with the correct one(case sensitive)
    if user_answer.strip().lower() == q["answer"].lower():
        print("Correct!") #print if answer is correct 
        score += 1    #increment the score by 1
    else:
    #print if the answer is wrong
        print("Wrong! The correct answer is", q["answer"]) 
#print the final score
print("\nYour final score is:", score, "out of", len(questions))
