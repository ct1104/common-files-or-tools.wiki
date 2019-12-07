from selenium import webdriver
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities


if __name__ == '__main__':

    # enable browser logging
    d = DesiredCapabilities.CHROME
    d['loggingPrefs'] = {'browser': 'ALL'}
    driver = webdriver.Chrome(executable_path="chromedriver.exe",desired_capabilities=d)

    # load the desired webpage
    driver.get('http://foo.com')

    # print messages
    for entry in driver.get_log('browser'):
        print(entry)