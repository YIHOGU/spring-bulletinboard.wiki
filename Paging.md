1. 직접 구현

2. JPA

Pageable.java 파일  
public interface Pageable {  
	static Pageable unpaged() {  
		return Unpaged.INSTANCE;  
	}  
	default boolean isPaged() {  
		return true;  
	}  
	default boolean isUnpaged() {  
		return !isPaged();  
	}  
	int getPageNumber();  
	int getPageSize();  
	long getOffset();  
	Sort getSort();  
	default Sort getSortOr(Sort sort) {  
		Assert.notNull(sort, "Fallback Sort must not be null!");  
		return getSort().isSorted() ? getSort() : sort;  
	}  
	Pageable next();  
	Pageable previousOrFirst();  
	Pageable first();  
	boolean hasPrevious();  
}  
  
에러1  
Inconvertible types; cannot cast 'java.lang.Object' to 'LinkedHashMap.Entry'  
해시맵형태로 제공되는 데이터로 인해 에러 발생  
디버그에서 값이 모델에 저장되는 것은 확인 가능
![paging](https://user-images.githubusercontent.com/45706618/84478505-5fdf5880-accc-11ea-8cd8-c8a0a1e75887.JPG)
