/**
 * Definition for singly-linked list.
 * class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) {
 *         val = x;
 *         next = null;
 *     }
 * }
 */
public class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode hore=head;
        ListNode turtle=head;

        while(hore!=null && hore.next!=null){
            hore=hore.next.next;        //move 2 step forward
            turtle=turtle.next;     //move 1 step forward

            if(hore==turtle){       //means hore and turtle both are at same position (if they meet)
                return true;
            }
        }
        return false;
    }
}
