package loopback;

import java.util.ArrayList;
import java.util.Iterator;

public class LoopBagImpl<E> implements LoopBag<E>{
	
	private E[] loopBagArray;
	private int indexPointer = -1;
	private int size;
	
	/**
	 * initialization of the fixed loopbag 
	 */
	 @SuppressWarnings("unchecked")
	public LoopBagImpl(int size) {
		 this.size = size;
		 this.loopBagArray = (E[]) new Object[size];
		 
	 }
	

	@Override
	public void insert(E item) {
		if(indexPointer+1 < size){
		loopBagArray[++indexPointer] = item;
		}else{
			//move all other elements by deleting element at first position. 
			for(int i=0;i<size;i++){
				if(i+1 < size)
				loopBagArray[i]=loopBagArray[i+1];
			}
			
			loopBagArray[indexPointer] = item;
		}
	}

	@Override
	public int size() {
		return indexPointer+1;
	}

	@Override
	public boolean isEmpty() {
		return size()==0;
	}

	@Override
	public boolean contains(E item) {
		boolean isContains = false;
		for(E item1 : loopBagArray){
			if(item1.equals(item)){
				isContains = true;
			}
		}
		return isContains;
	}

	@Override
	public void union(LoopBag<E> lb) {
	//	lb.iterator();
		Iterator<E> it =  lb.iterator();
		
		
		while(it.hasNext()){
			
			E element = it.next();
			//insert only if the array of elements not contains in the current list.
			if(!this.contains(element))
			this.insert(element);
		}
		
	}

	@Override
	public Iterator<E> iterator() {

		
		return new Iterator<E>() {
			
			int cursor;
			int lastReturned = -1;
			int size = size();

			@Override
			public boolean hasNext() {
				return cursor != size;
			}

			@Override
			public E next() {
				  int i = cursor;
				  cursor = i + 1;
				return loopBagArray[lastReturned = i];
				
			}

			@Override
			public void remove() {
				   int numMoved = size - cursor - 1;
			        if (numMoved > 0)
			            System.arraycopy(loopBagArray, cursor+1, loopBagArray, cursor,
			                             numMoved);
			        loopBagArray[--size] = null;
				
			}
			

			
		};
	}
	
	
	@Override
	public String toString() {
			String output = "";
			for(int i=0;i<loopBagArray.length;i++){
				output+=loopBagArray[i]+" ";
			}
			return output;
	}
	

}
