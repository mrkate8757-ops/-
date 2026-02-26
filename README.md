# -
import random

def choose_difficulty():
    print("選擇難度：")
    print("1. 簡單 (1~50，10次機會)")
    print("2. 普通 (1~100，7次機會)")
    print("3. 困難 (1~200，5次機會)")
    
    choice = input("請輸入 1 / 2 / 3: ")
    
    if choice == "1":
        return 50, 10
    elif choice == "2":
        return 100, 7
    elif choice == "3":
        return 200, 5
    else:
        print("輸入錯誤，預設為普通模式。")
        return 100, 7


def play_game():
    print("🎮 歡迎來到猜數字遊戲！")
    
    max_number, attempts = choose_difficulty()
    secret_number = random.randint(1, max_number)
    
    print(f"\n我已經選好 1 到 {max_number} 之間的數字！")
    
    while attempts > 0:
        try:
            guess = int(input(f"\n請輸入你的猜測 (剩餘 {attempts} 次): "))
        except ValueError:
            print("請輸入有效的數字！")
            continue
        
        if guess == secret_number:
            print("🎉 恭喜你猜對了！")
            break
        elif guess < secret_number:
            print("太小了！")
        else:
            print("太大了！")
        
        attempts -= 1
    
    if attempts == 0 and guess != secret_number:
        print(f"\n😢 你輸了！正確答案是 {secret_number}")


if __name__ == "__main__":
    play_game()
