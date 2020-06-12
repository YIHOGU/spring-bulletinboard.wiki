1. 직접 구현

2. JPA

Pageable.java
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
  ㅇ