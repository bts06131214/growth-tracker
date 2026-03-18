# growth-tracker
self develop
import datetime

FILENAME = "growth_log.txt"

def add_log():
    content = input("今天你完成了什么成长？👉 ")
    date = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")

    with open(FILENAME, "a", encoding="utf-8") as f:
        f.write(f"{date} - {content}\n")

    print("✅ 记录成功！")

def view_logs():
    try:
        with open(FILENAME, "r", encoding="utf-8") as f:
            logs = f.readlines()
            if not logs:
                print("📭 暂无记录")
            else:
                print("\n📚 成长记录：")
                for log in logs:
                    print(log.strip())
    except FileNotFoundError:
        print("📭 还没有任何记录")

def main():
    while True:
        print("\n🌱 个人成长打卡系统")
        print("1️⃣ 添加记录")
        print("2️⃣ 查看记录")
        print("3️⃣ 退出")

        choice = input("请选择功能：")

        if choice == "1":
            add_log()
        elif choice == "2":
            view_logs()
        elif choice == "3":
            print("👋 再见，继续成长！")
            break
        else:
            print("❌ 输入错误，请重新选择")

if __name__ == "__main__":
    main()
 growth-tracker/
│
├── app.py              # 主程序（后端）
├── data.txt            # 数据存储
├── templates/
│   └── index.html      # 网页
├── static/
│   └── style.css       # 样式（可选）
└── README.md
