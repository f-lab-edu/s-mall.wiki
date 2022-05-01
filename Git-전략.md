![git전략](https://user-images.githubusercontent.com/17060341/164006379-1321f179-3df3-42f9-81a6-194df74d8046.png)

***

<div font-size="20"><b>브랜치는 다음 3가지를 갖는다.</b></div><br/>
<ul>
<li>master</li>
<ul><li>최종적으로 배포되는 브랜치</li></ul>
<li>develop</li>
<ul><li> 개발을 진행할 브랜치로 배포 가능할 정도의 기능을 완성시키면 테스트 후 master 브랜치로 머지한다.</li></ul>
<li>feature</li>
<ul><li> 기능 추가 및 이슈에 따른 처리를 위한 브랜치이다.</li></ul>
<ul><li> feature 브랜치는 이슈 번호에 따라 feature-#[이슈번호] 형태로 브랜치된다.</li></ul>
<ul><li> 기능 구현이 완료되면 pull request를 보내 팀원간 협의한 후 develop 브랜치에 머지한다.</li></ul>
</ul>

***

<div font-size="20"><b>브랜치 전략의 선정 이유</b></div><br/>

* 일반적으로 사용되는 develop 브랜치로 feature가 병합될 경우 테스트 서버로 자동으로 전달되고 검토 후 master로 병합되는 프로세스를 가지는 간단한 방법

<div font-size="20"><b>선택 브랜치 전략 장점</b></div><br/>

> 1. 각 이슈 별로 pull request를 통해 리뷰를 받고 develop로 병합되 리뷰의 단위가 명확해진다.
> 2. develop에서 전체적인 테스트를 거치고 master 브랜치로 머지가 되어 master는 신뢰할 수 있게 된다.

