![git전략](https://user-images.githubusercontent.com/17060341/164006379-1321f179-3df3-42f9-81a6-194df74d8046.png)

***
<div font-size="20"><b>브랜치는 다음 3가지를 갖는다.</b></div>
<ul>
<li>master</li>
<ul><li>최종적으로 배포되는 브랜치</li></ul>
<li>develop</li>
<ul><li> 개발을 진행할 브랜치로 배포 가능할 정도의 기능을 완성시키면 테스트 후 master 브랜치로 머지한다.</li></ul>
<li>feature</li>
<ul><li> 기능 추가 및 이슈에 따른 처리를 위한 브랜치이다.</li></ul>
<ul><li> feature 브랜치는 이슈 번호에 따라 feature-#[이슈번호] 형태로 브랜치된다.</li></ul>
<ul><li> 기능 구현이 완료되면 pull request를 보내 팀원간 협의한 후 develop 브랜치에 머지한다.
</ul>

