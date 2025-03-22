# branch  
자동으로 브랜치를 만든다면, 편하기는 하겠지만, 가끔 글자가 꺠질 수 있기 때문에(보통 한국어를 사용하면 생김). 브랜치의 더 효율적인 관리를 위해서 아래 두 개의 방법으로 브랜치를 만들면 좋을 것 같습니다.  
* \<name or nickname or initials\>/issue\<issue_number\>
* \<issue_number\>-\<name or nickname or initials\>  

예를 들어 siwonpada/issue76 혹은 76-psw로 브랜치를 생성하면 좋을 것 같습니다.  
첫번째와 같은 경우 vscode의 extention인 [Github Pull Request](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)를 사용하면 바로 생성이 되니 참고 바랍니다.  
두번째는 딱히 그런것은 없음. 

# Issue
이슈를 열고 싶을때, 이슈 템플릿을 사용하는 것을 권장합니다. 또한 프로젝트와 관련된 설정을 하도록 합시다(이슈의 크기, iter 등).  
이슈를 해결하기 전에 자신의 해당 이슈에 할당하고, 프로젝트의 start date를 제대로 기입합시다. 또한 자신이 생각했을 때, 해당 이슈가 끝날 것같은 시점을 end date에 기입하도록 합시다. 

# Pull Request
PR을 열때, 우리는 reviewer를 할당하게 됩니다. 이때, 개인을 부르지 말고, github의 Teams기능을 활용하여 @group-be를 reviewer로 할당하여 더 유연한 관리를 추구합시다.