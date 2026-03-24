"""
Facebook Group Scraper - Selenium Version
نسخة مبسطة للمبتدئين
يتطلب: pip install selenium beautifulsoup4 pandas webdriver-manager
"""

import time
import csv
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.chrome.service import Service
import pandas as pd

class FacebookSeleniumScraper:
    """
    استخراج بيانات مجموعات فيسبوك باستخدام Selenium
    """
    
    def __init__(self):
        """تهيئة متصفح Chrome"""
        options = webdriver.ChromeOptions()
        options.add_argument("--disable-blink-features=AutomationControlled")
        options.add_experimental_option("excludeSwitches", ["enable-automation"])
        options.add_experimental_option('useAutomationExtension', False)
        
        service = Service(ChromeDriverManager().install())
        self.driver = webdriver.Chrome(service=service, options=options)
        self.driver.execute_script("Object.defineProperty(navigator, 'webdriver', {get: () => undefined})")
        
        self.wait = WebDriverWait(self.driver, 10)
    
    def login(self, email: str, password: str):
        """
        تسجيل الدخول إلى فيسبوك
        
        Args:
            email: البريد الإلكتروني
            password: كلمة المرور
        """
        print("🔐 جاري تسجيل الدخول...")
        self.driver.get("https://www.facebook.com/login")
        
        # إدخال البريد
        email_input = self.wait.until(EC.presence_of_element_located((By.ID, "email")))
        email_input.send_keys(email)
        
        # إدخال كلمة المرور
        password_input = self.driver.find_element(By.ID, "pass")
        password_input.send_keys(password)
        password_input.send_keys(Keys.RETURN)
        
        time.sleep(5)
        print("✅ تم تسجيل الدخول بنجاح")
    
    def scrape_group_members(self, group_url: str, max_members: int = 100) -> list:
        """
        استخراج أعضاء المجموعة
        
        Args:
            group_url: رابط المجموعة
            max_members: الحد الأقصى للأعضاء
            
        Returns:
            قائمة الأعضاء
        """
        print(f"👥 جاري استخراج الأعضاء من {group_url}...")
        self.driver.get(group_url)
        time.sleep(5)
        
        # الذهاب إلى صفحة الأعضاء
        try:
            members_link = self.driver.find_element(By.XPATH, "//a[contains(@href, '/members')]")
            members_link.click()
            time.sleep(3)
        except:
            print("⚠️ لم يتم العثور على رابط الأعضاء")
        
        members = []
        scroll_count = 0
        
        while len(members) < max_members and scroll_count < 30:
            # استخراج أسماء الأعضاء الظاهرين
            name_elements = self.driver.find_elements(By.XPATH, "//a[contains(@href, '/user/')]//span")
            
            for elem in name_elements:
                name = elem.text.strip()
                if name and name not in members:
                    members.append(name)
                    if len(members) % 20 == 0:
                        print(f"   استخرج {len(members)} عضواً...")
            
            # التمرير لأسفل
            self.driver.execute_script("window.scrollBy(0, 800)")
            time.sleep(2)
            scroll_count += 1
        
        print(f"✅ تم استخراج {len(members)} عضواً")
        return members[:max_members]
    
    def scrape_group_posts(self, group_url: str, max_posts: int = 50) -> list:
        """
        استخراج منشورات المجموعة
        
        Args:
            group_url: رابط المجموعة
            max_posts: الحد الأقصى للمنشورات
            
        Returns:
            قائمة المنشورات
        """
        print(f"📝 جاري استخراج المنشورات من {group_url}...")
        self.driver.get(group_url)
        time.sleep(5)
        
        posts = []
        scroll_count = 0
        
        while len(posts) < max_posts and scroll_count < 30:
            # استخراج المنشورات
            post_elements = self.driver.find_elements(By.XPATH, "//div[@data-pagelet='FeedUnit_0']//div[@dir='auto']")
            
            for elem in post_elements:
                text = elem.text.strip()
                if text and text not in [p.get('content') for p in posts]:
                    posts.append({
                        "content": text,
                        "time": time.strftime("%Y-%m-%d %H:%M:%S")
                    })
                    if len(posts) % 10 == 0:
                        print(f"   استخرج {len(posts)} منشوراً...")
            
            # التمرير
            self.driver.execute_script("window.scrollBy(0, 600)")
            time.sleep(2)
            scroll_count += 1
        
        print(f"✅ تم استخراج {len(posts)} منشوراً")
        return posts[:max_posts]
    
    def save_to_csv(self, data: list, filename: str, data_type: str = "members"):
        """
        حفظ البيانات في CSV
        """
        if data_type == "members":
            with open(filename, 'w', newline='', encoding='utf-8-sig') as f:
                writer = csv.writer(f)
                writer.writerow(["name"])
                for item in data:
                    writer.writerow([item])
        else:
            df = pd.DataFrame(data)
            df.to_csv(filename, index=False, encoding='utf-8-sig')
        
        print(f"💾 تم حفظ البيانات في {filename}")
    
    def close(self):
        """إغلاق المتصفح"""
        self.driver.quit()


# ============== جزء التنفيذ ==============

if __name__ == "__main__":
    print("=" * 50)
    print("برنامج استخراج بيانات مجموعات فيسبوك - Selenium")
    print("=" * 50)
    
    scraper = FacebookSeleniumScraper()
    
    # تسجيل الدخول
    email = input("أدخل بريد فيسبوك الإلكتروني: ").strip()
    password = input("أدخل كلمة المرور: ").strip()
    
    if email and password:
        scraper.login(email, password)
    else:
        print("❌ لم يتم إدخال بيانات الدخول")
        scraper.close()
        exit()
    
    # رابط المجموعة
    group_url = input("\nأدخل رابط مجموعة فيسبوك: ").strip()
    
    if not group_url:
        print("❌ لم يتم إدخال رابط")
        scraper.close()
        exit()
    
    # اختيار نوع الاستخراج
    print("\nماذا تريد استخراج؟")
    print("  1. أعضاء المجموعة")
    print("  2. منشورات المجموعة")
    choice = input("اختر (1/2): ").strip()
    
    if choice == "1":
        limit = input("كم عضواً تريد استخراج؟ (اتركه فارغاً لاستخراج 100): ").strip()
        limit = int(limit) if limit.isdigit() else 100
        members = scraper.scrape_group_members(group_url, limit)
        scraper.save_to_csv(members, "group_members.csv", "members")
    
    elif choice == "2":
        limit = input("كم منشوراً تريد استخراج؟ (اتركه فارغاً لاستخراج 50): ").strip()
        limit = int(limit) if limit.isdigit() else 50
        posts = scraper.scrape_group_posts(group_url, limit)
        scraper.save_to_csv(posts, "group_posts.csv", "posts")
    
    else:
        print("❌ اختيار غير صحيح")
    
    scraper.close()
    print("\n✅ انتهى البرنامج!")
