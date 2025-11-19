initial_stats = {
    "population": 140,
    "gdp": 3.5,
    "happiness": 60,
    "gold": 100,
    "silver": 120,
    "iron": 200,
    "wood": 300,
    "pollution": 123
}

stats = initial_stats.copy()

history = []

questions = [
    {
        "q": "A big cyclone hits coastal areas. What will you do?",
        "options": [
            ("1. Wait for reports", {"happiness": -3}),                         
            ("2. Send emergency help", {"happiness": 3, "population": -1}),     
            ("3. Let locals handle it", {"happiness": -5})                      
        ]
    },
    {
        "q": "A foreign nation offers a cheap metal trade deal. Your move?",
        "options": [
            ("1. Sign the deal", {"iron": 40, "gdp": 0.1}),                     
            ("2. Delay the deal", {"happiness": -1}),                            
            ("3. Reject the offer", {"gdp": -0.2})                       
        ]
    },
    {
        "q": "Farmers are complaining about low crop prices.",
        "options": [
            ("1. Give fertilizer subsidy", {"happiness": 2, "gdp": -0.2}),        
            ("2. Do nothing", {"happiness": -3}),                              
            ("3. Increase support price", {"happiness": 3, "gdp": -0.2})          
        ]
    },
    {
        "q": "A nearby country wants to improve trade relations.",
        "options": [
           ("1. Avoid for now", {"happiness": -1}),                             
           ("2. Sign deal", {"gdp": 0.6}),                                        
           ("3. Study their proposal", {"gdp": 0.1})                              
        ]
    },
    {
        "q": "A rare disease is spreading slowly.",
        "options": [
            ("1. Wait and observe", {"happiness": -2}),                         
            ("2. Start vaccination", {"happiness": 2, "gdp": -0.3}),              
            ("3. Issue health warning", {"happiness": 1})                       
        ]
    },
    {
        "q": "A famous tourist spot is becoming dirty and crowded.",
        "options": [
            ("1. Increase entry fees", {"gdp": 0.4, "happiness": -1}),
            ("2. Limit tourists", {"happiness": -1}),              
            ("3. Add cleaning staff", {"happiness": 2, "gdp": -0.1})           
        ]
    },
    {
        "q": "Youth want more sports facilities.",
        "options": [
            ("1. Build stadiums", {"happiness": 3, "gdp": -0.4}),                 
            ("2. Do nothing right now", {"happiness": -2}),                      
            ("3. Upgrade playgrounds", {"happiness": 2, "gdp": -0.2})             
        ]
    },
    {
        "q": "A drought is reducing water supply.",
        "options": [
            ("1. Bring water from nearby state", {"happiness": 2, "gdp": -0.1}),  
            ("2. Ration water", {"happiness": -2}),                      
            ("3. Start awareness drive", {"happiness": 1})           
        ]
    },
    {
        "q": "Public transport is overcrowded.",
        "options": [
            ("1. Buy new buses", {"happiness": 3, "gdp": -0.4}),                  
            ("2. Blame traffic", {"happiness": -3}),                            
            ("3. Add temporary buses", {"happiness": 2, "gdp": -0.3})             
        ]
    },
    {
        "q": "A new social media trend is causing panic.",
        "options": [
            ("1. Ignore, it will fade", {"happiness": -1}),                      
            ("2. Block the trend", {"happiness": -2}),              
            ("3. Clarify with official message", {"happiness": 2})         
        ]
    },
    {
        "q": "Electricity bills have gone up unexpectedly.",
        "options": [
            ("1. Say prices are fair", {"happiness": -3}),                      
            ("2. Give rebate to poor families", {"happiness": 2, "gdp": -0.3}),    
            ("3. Reduce charges temporarily", {"happiness": 3, "gdp": -0.2})
        ]
    },
    {
        "q": "An old bridge needs urgent repairs.",
        "options": [
            ("1. Repair immediately", {"happiness": 3, "gdp": -0.2}),              
            ("2. Repair half the bridge now", {"happiness": 1, "gdp": -0.1}),     
            ("3. Delay for budget reasons", {"happiness": -3})                  
        ]
    }
]

def apply_changes(change_dict):
    for key in change_dict:
        stats[key] = stats[key] + change_dict[key]


turn = 1
question_index = 0

while turn <= 20 and question_index < len(questions):

    print("\n=================================")
    print("TURN", turn)
    print("=================================")
    print("Population :", stats["population"], "crore")
    print("GDP        :", round(stats["gdp"], 2), "trillion USD")
    print("Happiness  :", stats["happiness"])
    print("Gold       :", stats["gold"])
    print("Silver     :", stats["silver"])
    print("Iron       :", stats["iron"])
    print("Wood       :", stats["wood"])
    print("Pollution  :", stats["pollution"])
    print("=================================\n")

    question = questions[question_index]
    print("Question:", question["q"])

    options = question["options"]

    for option in options:
        print(option[0])

    user_choice = int(input("\nChoose an option (1-3): "))
    chosen_option = options[user_choice - 1]

    change_this_turn = chosen_option[1]
    apply_changes(change_this_turn)
    history.append(change_this_turn)

    print("\n--- Changes This Turn ---")

    for key in change_this_turn:
        value = change_this_turn[key]
        if value > 0:
            sign = "+"
        else:
            sign = ""
        print(key.capitalize(), ":", sign + str(value))

    print("\n------------------------------------------------------------\n")

    turn = turn + 1
    question_index = question_index + 1

print("\n======================================")
print("       PRIME MINISTER TENURE END")
print("======================================")

print("\nFINAL COUNTRY STATS:")
for key in stats:
    print(key.capitalize() + ":", stats[key])

print("\nThank you for playing Conquer The World game!\nTeam:")
print("Arun (1/24/SET/BCS/109)\nAryan (1/24/SET/BCS/123)\nSidh (1/24/SET/BCS/437)")
