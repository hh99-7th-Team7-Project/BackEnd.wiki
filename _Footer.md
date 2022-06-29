@Transactinal 관련 del save 문제

transactinal이 db에 조작을 할 때 "결제는 다른 사람과 독립적으로 이루어지며, 과정 중에 다른 연산이 끼어들 수 없다. 오류가 생긴 경우 연산을 취소하고 원래대로 되돌린다. 성공할 경우 결과를 반영한다." 같은 상황을 위해 사용한다고 알고 있었다.

따라서 Coffee를 put 할 때도 당연히 transactinal 어노테이션을 붙여줬는데, "deleted instance passed to merge" 같은 오류가 뜨면서 put이 되지 않았다.

찾아보니까 transactinal 어노테이션은 commit을 하지 않고 db를 지운 다음, 다시 save를 하려고 할 때 발생한다는 것을 알게 됐다. (참조 페이지 : https://stackoverflow.com/questions/26388848/why-am-i-getting-deleted-instance-passed-to-merge-when-merging-the-entity-first)

하지만 coffee를 수정 할 때, 커피의 price 개수가 바뀔 수도 있으므로 가장 깔끔한 방법이 price entity를 삭제하고 다시 생성하는 것이라 생각하기에 어쩔 수 없이 transactinal 어노테이션을 제거했다.